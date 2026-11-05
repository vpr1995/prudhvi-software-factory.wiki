Moved from `docs/build/plan.md` on 2026-10-30.

# Plan: Agent-Safe Rush Monorepo (copy)

Copy of the approved plan from `~/.claude/plans/i-want-to-build-inherited-starfish.md`, kept in the repo so a new session can resume. Section 13 holds the status at the Wave 2 pause. The live resume guide is [[Status]].

**Update 2026-11-04 (PR #43).** The repo owner removed the gate system, the Claude Code hooks, the gate fixtures, and the Python and Go support. **Gate strategy: to be rethought (owner, 2026-11-04).** Sections and items that no longer apply are marked "Dropped" or "removed in PR #43". The section numbers stay. Where an item needed a gate, the text now names the current mechanism: git hooks (pre-commit, commit-msg, pre-push) and `ci.yml`. See [[Status]] section 0 for the current state.

## Context

The repo `projects-monorepo` is empty. It has no commits. The branch is `master`.

Agents will write most of the code in this repo. Humans will not read each diff. The original plan used gates to keep the code quality high and hard to weaken. PR #43 dropped the gates (see the update above).

This plan applies the layered flow from the article "Solving code review at Anthropic":

1. Verify work before the PR.
2. Run AI review and security review on each PR.
3. Run blocking CI.
4. Set human approval by risk.
5. Use a merge queue.
6. Use flags and staged release.
7. Make rollback fast.

User decisions:

- Monorepo tool: **Rush.js**, with pnpm.
- Layout: `projects/<name>/`. Each project has its own `contracts`, plus **Next.js** (web), **Fastify** (api), or both, plus its own CDK `infra`.
- Infrastructure as code: **AWS CDK**.
- CI: **GitHub + GitHub Actions**.
- Scope: full scaffold. It includes two sample projects, and they pass all checks.

Rule for all phases: **each phase leaves the repo green.** Make a commit at the end of each phase.

---

## 1. Repo layout

```
.claude/
  settings.json            # permissions only (hooks removed in PR #43)
  skills/                  # project skills
  agents/                  # fresh-context reviewer subagents
.github/
  workflows/               # CI (high risk, human review)
  CODEOWNERS
  pull_request_template.md
  rulesets/                # JSON for the gh api script
projects/
  <project-name>/          # one product. Each part below is one Rush project.
    contracts/             # Zod schemas + types for THIS project only (always present)
    web/                   # Next.js (App Router) – optional
    api/                   # Fastify – optional
    infra/                 # AWS CDK app for THIS project (stacks for its web/api)
  sample-fullstack/        # sample: contracts + web + api + infra
  sample-api-only/         # sample: contracts + api + infra
packages/                  # shared, project-neutral code
  flags/                   # feature flag client (typed flag names)
  logger/                  # pino wrapper
  result/                  # Result<T, E> + AppError base
  cdk-constructs/          # shared, cdk-nag-clean L3 constructs (api service, web site)
tooling/
  eslint-config/           # flat config (high risk)
  tsconfig/                # base tsconfigs (high risk)
  vitest-config/           # shared config + coverage thresholds (high risk)
common/
  config/rush/             # rush configs, command-line.json, pnpm-lock
  git-hooks/               # pre-commit, commit-msg, pre-push
  autoinstallers/          # lint-staged, commitlint, prettier
evals/reviewer/            # incident cases for the reviewer
scripts/                   # git hook and security scripts (gate scripts removed in PR #43)
CLAUDE.md  REVIEW.md  AGENTS.md -> CLAUDE.md symlink
docs/  (adr/, standards/, runbooks/)
rush.json
```

Rush project names: `@<project>/contracts`, `@<project>/web`, `@<project>/api`, `@<project>/infra`, `@shared/<pkg>`, `@tooling/<pkg>`.

Rush tags: `project:<name>`, `kind:web|api|contracts|infra`, `shared`, `tooling`. Use `rush build --only tag:project:<name>` to build one product.

A project has `contracts` + at least one of `web` / `api`. The `new-project` skill makes the folders and adds the Rush entries.

Only `packages/*` get `shouldPublish: true`. Project parts and tooling do not publish. This stops change-file noise. `rush change --verify` only checks projects that publish.

Import rules (enforced in §2.2):

- `web` → own `contracts` + `packages/*`. Never `api`.
- `api` → own `contracts` + `packages/*`. Never `web`.
- `contracts` → only `zod`. No imports from `web`, `api`, `infra`.
- `infra` → own `contracts` (types only) + `packages/cdk-constructs`.
- A project never imports another project. Shared code goes to `packages/*` (needs a human, see CODEOWNERS).
- `packages/*` never import from `projects/*`.

Next.js uses shared packages through **built `dist` output**. It does not use `transpilePackages`. Reason: each package then has one build path, and the Rush build cache works.

---

## 2. Standards (TypeScript-first)

### 2.1 TypeScript (`tooling/tsconfig`)

- `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noPropertyAccessFromIndexSignature`, `verbatimModuleSyntax`, `noFallthroughCasesInSwitch`, `useUnknownInCatchVariables`.
- ESM only. Use project references for type checks.

### 2.2 ESLint flat config (`tooling/eslint-config`)

- Base: `typescript-eslint` `strictTypeChecked` + `stylisticTypeChecked`.
- Plugins:
  - `eslint-plugin-boundaries`: the import rules in §1 (element types from the `projects/<name>/<kind>` path; cross-project imports are errors).
  - `eslint-plugin-import-x`: no cycles, no extraneous deps.
  - `eslint-plugin-unicorn`: subset.
  - `eslint-plugin-sonarjs`: cognitive complexity ≤ 15.
  - `eslint-plugin-security`.
  - `@eslint-community/eslint-plugin-eslint-comments`: `require-description`, `no-unlimited-disable`.
  - `eslint-plugin-vitest`: `no-focused-tests`, `no-disabled-tests`, `expect-expect`.
  - `eslint-plugin-react`, `react-hooks`, `jsx-a11y`, `@next/eslint-plugin-next` (web only).
  - `eslint-plugin-n` (api only).
  - `eslint-plugin-awscdk` or custom rules (infra): no hard-coded account IDs, no `RemovalPolicy.DESTROY` on stateful resources outside `dev`.
- Key rules: `no-explicit-any`, `ban-ts-comment` (no `@ts-ignore`; `@ts-expect-error` needs a description), `no-floating-promises`, `no-misused-promises`, `switch-exhaustiveness-check`, `no-console` (use logger), `max-lines` 400 per file, `max-lines-per-function` 80, `no-restricted-imports` (no `lodash` full import, no `moment`, no direct `process.env` outside `config.ts`).
- `linterOptions.reportUnusedDisableDirectives: "error"`.
- Inline disables: each disable needs a description. The disable count in CI was part of `check-gates`. Dropped: removed in PR #43.
- Run with `--max-warnings 0`.

### 2.3 Format and commits

- Prettier (autoinstaller). Rush runs `rush prettier` through lint-staged.
- Conventional Commits through commitlint.

### 2.4 Coding conventions (`docs/standards/coding-conventions.md`, linked from CLAUDE.md)

Rule: **each convention has a tool that enforces it.** A convention with no enforcer goes in REVIEW.md, so the AI reviewer checks it. Format of each entry in the doc: rule → good example → bad example → enforcer.

**A. Naming**

| Thing                      | Convention                                                                | Example                             | Enforcer                                               |
| -------------------------- | ------------------------------------------------------------------------- | ----------------------------------- | ------------------------------------------------------ |
| Variables, parameters      | camelCase                                                                 | `orderTotal`, `userId`              | `@typescript-eslint/naming-convention`                 |
| Functions, methods         | camelCase, verb first                                                     | `getUser()`, `calculateTax()`       | naming-convention                                      |
| Booleans                   | camelCase with `is/has/should/can` prefix                                 | `isActive`, `hasAccess`             | naming-convention (`types: ['boolean']`)               |
| Types, interfaces, classes | PascalCase, no `I`/`T` prefix                                             | `UserProfile`, not `IUserProfile`   | naming-convention                                      |
| React components           | PascalCase                                                                | `OrderSummary`                      | naming-convention + `react/jsx-pascal-case`            |
| React hooks                | camelCase with `use` prefix                                               | `useOrderTotal`                     | `react-hooks/rules-of-hooks`                           |
| Module-level constants     | UPPER_SNAKE_CASE (primitives only)                                        | `MAX_RETRY_COUNT`                   | naming-convention                                      |
| Zod schemas                | PascalCase + `Schema`; inferred type has the same name without `Schema`   | `CreateOrderSchema` → `CreateOrder` | custom lint rule in `tooling/eslint-config`            |
| Generic type params        | PascalCase, descriptive, `T` prefix allowed                               | `TItem`, `TResponse`                | naming-convention                                      |
| Files and folders          | kebab-case                                                                | `order-summary.tsx`, `get-user.ts`  | `unicorn/filename-case`                                |
| Test files                 | `<file>.test.ts(x)` next to the source; e2e in `e2e/*.spec.ts`            | `get-user.test.ts`                  | vitest `include` glob               |
| Env vars                   | UPPER_SNAKE_CASE, prefixed per project                                    | `SAMPLE_API_DB_URL`                 | Zod env schema in `config.ts`                          |
| API paths                  | kebab-case, plural nouns, versioned                                       | `/v1/order-items/:orderItemId`      | custom lint rule on route registration + contract test |
| JSON fields in API         | camelCase                                                                 | `{ "createdAt": ... }`              | Zod schemas in `contracts`                             |
| CDK construct IDs          | PascalCase                                                                | `new Bucket(this, 'AssetsBucket')`  | custom lint rule (infra)                               |
| AWS resource names         | do not set; let CDK generate                                              | —                                   | cdk-nag + custom rule                                  |
| Branches                   | `<type>/<short-kebab>`                                                    | `feat/order-export`                 | `commit-msg`/CI branch-name check                      |
| Abbreviations              | Write full words. Allowed list: `id`, `url`, `api`, `db`, `env`, `config` | `userId`, not `uid`                 | `unicorn/prevent-abbreviations` with allowlist         |

**B. Types and language**

- Use `type`, not `interface` (one way). Enforcer: `consistent-type-definitions: type`.
- No TS `enum`. Use `as const` objects + union types. Enforcer: `no-restricted-syntax` on `TSEnumDeclaration`.
- No `any`. Use `unknown` and narrow. No non-null `!`. Enforcer: `no-explicit-any`, `no-non-null-assertion`.
- No type casts with `as` except `as const`. Enforcer: `consistent-type-assertions: never` (allow `as const`).
- Explicit return types on exported functions. Enforcer: `explicit-module-boundary-types`.
- `import type` for type-only imports. Enforcer: `consistent-type-imports`.
- Named exports only. No default exports, except where Next.js requires them (`page.tsx`, `layout.tsx`, `route.ts`, config files). Enforcer: `import-x/no-default-export` with overrides.
- No barrel files (`index.ts` that re-exports) inside a project; one `index.ts` only at the package root. Enforcer: custom rule / `no-restricted-imports`.
- Import order: node built-ins → external → `@shared/*` → own project → relative. Enforcer: `import-x/order`.
- `const` by default. No `let` unless reassigned. No `var`. Enforcer: `prefer-const`, `no-var`.
- `async/await`, not `.then()` chains. Enforcer: `promise/prefer-await-to-then`.
- Immutable data: `readonly` on props and arrays in exported types. Enforcer: `prefer-readonly-parameter-types` (off for React props types; warn level in review).
- Use `===` only. Enforcer: `eqeqeq`.
- No magic numbers outside tests. Enforcer: `no-magic-numbers` (ignore 0, 1, -1).
- Max 3 function parameters; use an options object above that. Enforcer: `max-params: 3`.
- Max nesting depth 3. Use early returns. Enforcer: `max-depth`, `no-else-return`.

**C. Errors and logging**

- Domain functions return `Result<T, E>` (small helper in `packages/result`). Throw only for bugs (invariants). Enforcer: REVIEW.md + `no-throw-literal`.
- Error classes extend `AppError` with a `code` string in UPPER_SNAKE_CASE. Enforcer: custom rule.
- API errors use one envelope: `{ error: { code, message, requestId } }`. Enforcer: contract schema + Fastify error handler test.
- Log with `@shared/logger` only. Structured fields, no string concatenation. Never log secrets or PII fields (redact list in logger). Enforcer: `no-console`, Opengrep custom rule.

**D. Folder layout per kind**

- `api/src/`: `routes/<resource>/` (handler + schema wiring), `domain/` (pure logic, no Fastify), `adapters/` (DB, HTTP clients), `config.ts`, `server.ts`. `domain` cannot import `adapters` or `fastify`. Enforcer: boundaries rule.
- `web/src/`: `app/` (Next.js routes), `components/`, `features/<feature>/`, `lib/` (api client from `contracts`). Server Components by default; `"use client"` only in leaf components. Enforcer: boundaries + REVIEW.md.
- `contracts/src/`: one file per resource. Only Zod + types. No runtime logic. Enforcer: boundaries + dependency-cruiser.
- `infra/src/`: `stacks/`, `constructs/` (project-only), `config/<env>.ts`. Enforcer: boundaries.

**E. Comments and docs**

- Comments say _why_, not _what_. TSDoc on each exported function, type, and construct. Enforcer: `jsdoc/require-jsdoc` for exports.
- `TODO` needs an issue link: `TODO(#123): ...`. Enforcer: `no-warning-comments` + custom regex rule.
- No commented-out code. Enforcer: `sonarjs/no-commented-code`.

**F. Size and change rules**

- Validate all input at boundaries with Zod from the project's own `contracts`. API routes use `fastify-type-provider-zod`. Web uses the same schemas to parse responses.
- Read config once in `config.ts` through a Zod-parsed env. Do not read `process.env` elsewhere.
- Put each new user-visible behavior behind a flag from `packages/flags`.
- Each bug fix adds a test that fails before the fix.
- Each PR changes one thing. Soft limit: 400 changed lines. The PR size check in CI was part of `check-gates`. Dropped: removed in PR #43.

Changes to the conventions doc need a CODEOWNERS approval (a human reviews them).

### 2.5 Tests

- Vitest for all TS projects. Coverage thresholds in `tooling/vitest-config`: lines 80, branches 75. The 90% diff-coverage check is dropped (issue #19, closed as not planned in PR #43).
- API: `fastify.inject()` integration tests. Contract tests check that routes match the project's `contracts`.
- Web: Testing Library for components. Playwright for e2e and screenshot checks. `axe` checks in Playwright.
- Infra: CDK assertions (`Template.fromStack`), snapshot tests, and `cdk-nag` (AwsSolutions pack). Unresolved nag errors fail synth.
- Mutation testing (Stryker) on each `contracts` and api domain code. Nightly only, not on each PR.
- A test-deletion check (CI fails if a PR removes a test file or case without a `test-removal` label). Dropped: it was part of `check-gates`, removed in PR #43. Reviewers check test removals by hand (testing standard, section 4).

---

## 2A. Git hooks (`common/git-hooks/`)

Rush copies these files to `.git/hooks` on `rush install`. Each hook calls a Rush command, so the same logic runs in CI. Tools come from autoinstallers (no global installs).

| Hook                           | Runs                                                                                                                                                                                                                                                            | Blocks when    |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| `pre-commit`                   | `gitleaks` scan of staged files, then `lint-staged`: Prettier and ESLint on staged files. (The gate-file check, large-file check, and merge-marker check were dropped in PR #43.) | Any step fails |
| `prepare-commit-msg`           | Add the branch ticket id to the message, if present                                                                                                                                                                                                             | Never blocks   |
| `commit-msg`                   | `commitlint` (Conventional Commits) | Bad format     |
| `pre-push`                     | `rush audit`, only when `common/config/rush/pnpm-lock.yaml` changed since the merge base with `origin/main`. (The old checks were dropped in PR #43: change verify, build, test, typecheck, license check, Opengrep, Checkov.) | The audit fails |
| `post-checkout` / `post-merge` | If the lockfile changed: print "run `rush install`"                                                                                                                                                                                                             | Never blocks   |

Notes:

- Git hooks install only on `rush install`. `docs/onboarding.md` says this.
- `--no-verify` skips git hooks. CLAUDE.md rule 4 forbids it. No Claude hook blocks it now (`guard-bash.sh` was removed in PR #43). CI runs `rush check`, build, lint, test, and audit on each PR.

---

## 2B. Security checks: SAST, secrets, licenses, dependency audit

**Status after PR #43.** The table below is the original plan. What runs now: `gitleaks` at pre-commit, and `rush audit` at pre-push and in CI when the pnpm lockfile changes. `rush license-check` runs by hand. The Opengrep rules are in `tooling/opengrep`, but no hook or workflow runs them. The other controls were never built: `.github/workflows` has only `ci.yml` (no `sast.yml`, `deps.yml`, or `infra.yml`). The agent-edit column of the plan (Claude hooks) is dropped. Gate strategy: to be rethought (owner, 2026-11-04).

Rule: **use only open-source tools that run locally and in CI with no paid license.** Each tool runs the same command in the git hook and in CI (one script in `scripts/security/`, called from both).

Each control runs where it is possible: **commit/push time** (git hook) and **PR time** (CI, required check). The agent-edit layer (Claude hooks) was dropped in PR #43. CI is the real gate.

| Control | Open-source tool (license) | Git hook | CI (required) | Nightly |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------- | ------------------- |
| Secret scan | **gitleaks** (MIT), custom rules: AWS keys, JWT, private keys, `.env` values | pre-commit (`gitleaks protect --staged`) | `sast.yml`: scan PR commit range | full git history |
| Verified-secret scan | **TruffleHog** OSS (AGPL, used as a CLI only) `--only-verified` | — | `sast.yml` | full git history |
| SAST (rules + taint) | **Opengrep** (LGPL-2.1, open fork of Semgrep CE). Rulesets vendored into `tooling/opengrep/` (TS, Node, React, Next.js, Express/Fastify, JWT, SSRF, path traversal) + our custom rules | pre-push (changed files) | `sast.yml`, SARIF to PR annotations; any `ERROR` finding fails | full repo |
| SAST (lint) | `eslint-plugin-security`, `eslint-plugin-no-unsanitized` (MPL-2.0), `eslint-plugin-xss` | pre-commit | lint job | — |
| SAST (Node specific) | **njsscan** (LGPL-3.0) | — | `sast.yml` | — |
| AI security review | `anthropics/claude-code-security-review` action (MIT), `/security-review` | — | `claude-review.yml`; open findings block merge | — |
| IaC scan | **cdk-nag** (Apache-2.0) at synth (AwsSolutions pack); **Checkov** (Apache-2.0) on `cdk.out` templates; **cfn-lint** (MIT-0) | pre-push (infra changed) | `infra.yml` | — |
| Dependency audit | **audit-ci** (Apache-2.0) with `--pnpm`, `high: true`, allowlist in `audit-ci.jsonc` (each entry has a reason + expiry date) | pre-push | `deps.yml` | report + open issue |
| Dependency audit (2nd source) | **OSV-Scanner** (Apache-2.0) on `common/config/rush/pnpm-lock.yaml` | — | `deps.yml` | yes |
| License check | **license-checker-rseidelsohn** (BSD-3) with allowlist (MIT, Apache-2.0, BSD-2/3, ISC, 0BSD, MPL-2.0 for tools only); deny GPL/AGPL/SSPL/unknown in runtime deps | pre-push | `deps.yml` | — |
| New dependency control | `rush add` only; `strictPeerDependencies`; Rush `ensureConsistentVersions`; a lockfile change is high risk; `scripts/security/new-deps.ts` lists new deps in a PR comment (name, license, weekly downloads, age, maintainers) | — | `rush check` + CODEOWNERS on lockfile → new deps need a human | — |
| Malicious / typo-squat packages | `pnpm` `minimumReleaseAge` (block versions < 3 days old) + `onlyBuiltDependencies` allowlist (no unknown install scripts) | — | `rush install` fails | — |
| Supply chain (CI) | Actions pinned by SHA, checked by **pinact** (MIT); **zizmor** (MIT) audits workflow files; **OpenSSF Scorecard** (Apache-2.0) | — | `sast.yml` (zizmor, pinact) | Scorecard weekly |
| SBOM | **cdxgen** / `@cyclonedx/cyclonedx-npm` (Apache-2.0) per deployable | — | `release.yml` artifact | — |
| Container scan (if Fargate) | **Trivy** (Apache-2.0) image + filesystem | — | `release.yml` | yes |

GitHub-only features (CodeQL on private repos, secret-scanning push protection, dependency-review action) need GitHub Advanced Security on private repos. Plan: do not depend on them. If the repo is public or has GHAS, turn them on as an extra layer in `gh-setup.sh`.

Allowlists and rule files (`.gitleaks.toml`, `tooling/opengrep/**`, `audit-ci.jsonc`, `tooling/license-allowlist.json`, `.checkov.yaml`) need a human review. They were gate files before PR #43.

False positives: a human reviews each allowlist entry and gives a reason.

---

## 3. Claude Code hooks (`.claude/settings.json`) (dropped)

**Dropped (removed in PR #43).** The plan had hooks for SessionStart, PreToolUse (`protect-gates.sh`, `block-secrets.sh`, `guard-bash.sh`, `require-verify.sh`), PostToolUse (`post-edit.sh`, `typecheck-project.sh`, `post-bash.sh`), Stop and SubagentStop (`stop-gate.sh`), and UserPromptSubmit (`prompt-context.sh`). PR #43 removed all of them and `.claude/settings.pending.json`. Gate strategy: to be rethought (owner, 2026-11-04).

`.claude/settings.json` keeps permission rules only: allow the Rush wrapper and read-only git commands, and deny reads of `.env*`, `~/.aws/**`, and `~/.ssh/**`.

### 3.1 Stop hook: the agent cannot stop while something is broken (dropped)

**Dropped (removed in PR #43).** The Stop hook, the anti-skip scan, and `.claude/state/last-verify.json` are gone. The agent now runs `rush verify` by hand and shows the output (CLAUDE.md rule 1). Local checks can be skipped, so CI still runs build, lint, test, and audit on each PR.

---

## 4. Skills and agents

### 4.1 Skills (`.claude/skills/<name>/SKILL.md`)

| Skill                | Purpose                                                                                                                                                                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `implement-feature`  | The main flow: read CLAUDE.md + area REVIEW.md → write the plan → write a failing test → write code → run `verify` → run `pre-pr` → open the PR.                                                                                                  |
| `verify`             | Run build, lint, types, tests for impacted projects. Show the real output. Do not say "done" without the output.                                                                                                                                  |
| `e2e-verify`         | Start the api + web. Run Playwright. Take screenshots. For api: curl the changed routes. For infra: `cdk synth` + `cdk diff` against the dev stack (read-only).                                                                                   |
| `pre-pr`             | Run `bug-hunt`, then `/simplify`, then `/code-review`, then `/security-review`. Fix findings. Cap at 3 rounds. After round 3, stop and ask the human about the approach.                                                                          |
| `bug-hunt`           | Spawn the `fresh-reviewer` agent on the diff. Look for the root cause on bug fixes. Flag the bug class, not one line.                                                                                                                             |
| `pr-description`     | Write the PR body: Summary, Testing (commands + output), Risk tier + reason, How to revert, Flag name.                                                                                                                                            |
| `new-project`        | Scaffold `projects/<name>/` with `contracts` + chosen parts (`web`, `api`, or both) + `infra`. Adds Rush entries, tags, tsconfig, eslint, vitest, `rush-project.json`, area `REVIEW.md`.  |
| `add-project-part`   | Add `web` or `api` to an existing project.                                                                                                                                                                                                        |
| `new-shared-package` | Scaffold a `packages/*` package.                                                                                                                                                                                                                  |
| `new-api-route`      | Schema in the project's `contracts` → route → inject test → contract test.                                                                                                                                                                        |
| `new-web-page`       | Page → component tests → Playwright test → a11y check.                                                                                                                                                                                            |
| `new-cdk-construct`  | Construct → assertion tests → cdk-nag clean → snapshot.                                                                                                                                                                                           |
| `explain-area`       | Write an explainer for one slice of code (article: shared context).                                                                                                                                                                               |
| `incident-to-eval`   | Turn a revert or incident into a case in `evals/reviewer/`.                                                                                                                                                                                       |

### 4.2 Agents (`.claude/agents/`)

- `fresh-reviewer`: read-only. Gets only the diff, CLAUDE.md, REVIEW.md. Must give file + line evidence. Output starts with a count.
- `security-reviewer`: read-only. Auth, input validation, secrets, IAM in CDK.
- `infra-reviewer`: read-only. IAM least privilege, stateful resources, cost, `cdk diff` replacements.

---

## 5. CI (GitHub Actions)

Pin all actions by SHA. Set `permissions:` to least privilege on each workflow. Use OIDC for AWS (no long-lived keys).

### `ci.yml` (on `pull_request`)

**Status after PR #43.** `ci.yml` is the only workflow in `.github/workflows`. It runs on pull requests only, for any target branch. The diff is the PR head against the merge base with the target branch. Steps:

1. `rush install` (frozen lockfile), `rush check` (consistent versions).
2. `rush build --from <base>`.
3. `rush lint` and `rush test --impacted-by <base>`.
4. `rush audit`, only when `pnpm-lock.yaml` changed.

The plan listed more steps: `rush change --verify`, typecheck, diff coverage, a macOS matrix, Playwright e2e, a gate-integrity job, and a `dependency-cruiser` check. They are not in CI now. `rush verify` and `rush e2e` are manual. Gate strategy: to be rethought (owner, 2026-11-04).

### Security workflows (not built; detail in §2B)

- `sast.yml` – Opengrep, njsscan, gitleaks, TruffleHog (PR range), zizmor, pinact. Not built.
- `deps.yml` – audit-ci, OSV-Scanner, license check, new-deps report. Not built. `rush audit` in `ci.yml` covers part of it.
- `infra.yml` – per impacted project: `cdk synth` + cdk-nag + Checkov + `cdk diff` posted as a PR comment (OIDC read-only role). Not built.
- `scorecard.yml` – weekly OpenSSF Scorecard + SHA-pin check. Not built.

### `claude-review.yml` (not built)

- Claude Code GitHub Action with `/code-review` behavior. Reads CLAUDE.md + REVIEW.md. Posts inline findings tagged **Important / Nit / Pre-existing**. Re-review is diff-only after round 2. No repeated findings.
- `anthropics/claude-code-security-review` action.
- Open review threads block merge (ruleset: "require conversation resolution").

### `risk-classify.yml` (not built)

- `scripts/classify-risk.ts` (dropped: the risk classifier was removed in PR #43. TODO(owner): decide how the risk label gets set.): path rules + a Claude classifier. Sets label `risk:low|medium|high`. Low = docs, copy, tests only, additive behind a flag. High = auth, billing, `projects/*/infra/**`, `packages/cdk-constructs/**`, `packages/*` (shared blast radius), new dependencies, `.github/**`.
- A required status check reads the label and checks approvals: low = 0, medium = 1, high = 2 humans. Bot approvals do not count. The person who prompted the agent counts as a required reviewer.

### Other workflows (not built)

- `nightly.yml`: Stryker mutation tests, nightly review agent over old code, reviewer eval run on `evals/reviewer/`, `rush-pnpm outdated` + audit report (Renovate's Rush support is partial; verify before use, else use this job).
- `release.yml`: deploy `dev` on merge → `staging` → `prod` with GitHub Environment approval. CDK deploy through OIDC role.
- `rollback.yml`: one-step: re-deploy the last good build, or turn off a flag.

---

## 6. Protect the gates (dropped)

**Dropped (removed in PR #43).** The gate-file list, the `protect-gates.sh` hook, the `settings.json` deny rules for gate files, and the `check-gates` job that marked a PR `risk:high` are removed. Agents can edit any file. Gate strategy: to be rethought (owner, 2026-11-04).

What stays:

1. CODEOWNERS and human review: `platform/**`, `packages/**`, `tooling/**`, and `.github/**` are high risk.
2. ESLint: no `any`, no `ts-ignore`, no focused or skipped tests, and each disable needs a description.
3. Ruleset: no bypass for admins on `main`.

---

## 7. GitHub settings (not in files; scripted in `scripts/gh-setup.sh` with `gh api`)

- Ruleset on `main`: PR needed, required check (`ci`; the other §5 jobs are not built), require conversation resolution, dismiss stale approvals on push, require approval of the most recent push, linear history, no force push, no deletion, signed commits.
- Merge queue on `main` (CI runs on `merge_group`). `ci.yml` has no `merge_group` trigger now (PR #43). TODO(owner): decide on the merge queue.
- Environments: `dev`, `staging`, `prod` with required reviewers on `prod`.
- AWS OIDC IAM roles (read-only for diff, deploy role per env) – created by a bootstrap CDK stack, run once by a human.
- Secret scanning + push protection, CodeQL, dependency review: on only if the repo is public or has GHAS (extra layer, not required).

---

## 8. Docs (STE100 style)

- `CLAUDE.md` (short, ≤ 100 lines): stack, commands (`rush install`, `rush build`, `rush test`, `rush lint`), rules, non-goals, links to `docs/standards/*`. "Show output. Do not say done without output."
- `REVIEW.md` (root) + per-project `projects/<name>/REVIEW.md` + per-kind templates for web, api, infra: what failure looks like here, paths to skip, cap nits at 3, need file + line evidence, summary starts with a count.
- `.github/pull_request_template.md`: Summary, Testing, Risk, How to revert, Flag.
- `docs/adr/0001-*.md`: record the choices (Rush, dist builds, boundaries, flags).
- `docs/runbooks/rollback.md`, `docs/onboarding.md` (says: git hooks install only on `rush install`).

---

## 9. Article → artifact map (the outcome)

| Article practice                                        | Artifact                                                                                                                         | Where                     |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| Agent runs tests/build/lint before PR                   | `verify` skill (the Stop hook was dropped in PR #43)                                                                                                        | repo                      |
| Fresh-context diff review                               | `fresh-reviewer` agent, `bug-hunt` skill                                                                                         | repo                      |
| Bug-hunt / simplify / e2e skills                        | `pre-pr`, `/simplify`, `e2e-verify`                                                                                              | repo                      |
| Hooks run formatters + linters                          | pre-commit `lint-staged` (the PostToolUse hooks were dropped in PR #43)                                                                                                                | repo                      |
| CLAUDE.md + REVIEW.md                                   | root + per-area files                                                                                                            | repo                      |
| Fix recurring flags at the source                       | `incident-to-eval` skill, lint rules                                                                                             | repo                      |
| Required CI (lint, types, tests, build, multi-platform) | `ci.yml`                                                                                                                         | repo                      |
| AI review on each PR, severity tags                     | `claude-review.yml`                                                                                                              | repo                      |
| Security review that blocks                             | security action + conversation resolution                                                                                        | repo + GitHub setting     |
| SAST, secrets, licenses, dep audit (beyond article)     | §2B (partly built, see the status note there): Opengrep, njsscan, gitleaks, TruffleHog, audit-ci, OSV-Scanner, license-checker, Checkov, cdk-nag, zizmor (all open source) | repo                      |
| Hooks run checks before commit/push                     | git hooks §2A                                                                                                                    | repo                      |
| PR template (testing, revert)                           | `pull_request_template.md`, `pr-description`                                                                                     | repo                      |
| Risk tiers set by the change                            | `docs/standards/risk-tiers.md` (the `classify-risk` script and `risk-classify.yml` were dropped in PR #43)                                                                                          | repo                      |
| Always-human paths (CI, auth, infra)                    | CODEOWNERS (the gate protection was dropped in PR #43)                                                                                                     | repo + GitHub setting     |
| Bot approval does not count; re-approve on new commits  | ruleset                                                                                                                          | GitHub setting (scripted) |
| Merge queue                                             | ruleset + `merge_group` trigger                                                                                                  | GitHub setting (scripted) |
| Feature flags                                           | `packages/flags` (env/JSON-backed; swap for a vendor later)                                                                      | repo                      |
| Staged release                                          | `release.yml` dev → staging → prod                                                                                               | repo + GitHub envs        |
| Fast rollback                                           | `rollback.yml`, flag kill switch, runbook                                                                                        | repo                      |
| Round cap, diff-only re-review                          | `pre-pr` skill, review workflow prompt                                                                                           | repo                      |
| Incidents become evals; nightly review                  | `evals/reviewer/`, `nightly.yml`                                                                                                 | repo                      |
| Trusted-author list                                     | CODEOWNERS teams + classifier input                                                                                              | repo (needs GitHub teams) |
| **Stubbed / out of scope**                              | Real `latest`/`stable` channels, incident dashboards, circuit breakers on revert rate, metrics on human time                     | later                     |

---

## 10. Phases (each ends green, with a commit on a new branch from `main`)

1. **Bootstrap**: create `main`, `rush init`, pin Node + pnpm + Rush in `rush.json`, `.nvmrc`, autoinstallers (lint-staged, commitlint, prettier, gitleaks wrapper, license-checker), git hooks (§2A), Prettier, commitlint.
2. **Tooling**: `tooling/tsconfig`, `tooling/eslint-config`, `tooling/vitest-config`, `tooling/opengrep`, `audit-ci.jsonc`, license allowlist, `.gitleaks.toml`, `dependency-cruiser`.
3. **Shared packages**: `logger` → `flags`.
4. **Sample projects**: `projects/sample-fullstack/{contracts,api,web}` (health + one route + one page that calls it) and `projects/sample-api-only/{contracts,api}`.
5. **Tests**: unit, inject, Playwright, coverage thresholds.
6. **Infra**: `packages/cdk-constructs` + `projects/*/infra` (api on Lambda or ECS Fargate, web on CloudFront + S3/Lambda via OpenNext), cdk-nag, Checkov, assertion tests. Confirm compute choice with the user at this phase.
7. **Claude hooks** + `settings.json`. Dropped: the hooks were removed in PR #43. `settings.json` keeps permission rules.
8. **Skills + agents**.
9. **CI workflows** (ci, security, infra, review, risk) + `check-gates.ts` + `classify-risk.ts`. Only `ci.yml` was built. `check-gates.ts` and `classify-risk.ts` were removed in PR #43.
10. **`gh-setup.sh`** (the human runs it after pushing to GitHub).
11. **Docs**: CLAUDE.md, REVIEW.md files, ADRs, runbooks, PR template.
12. **Gate fixtures** script (§11). Dropped: removed in PR #43 (issue #28, closed as not planned).

---

## 11. Verification

Happy path:

- `rush install && rush build && rush lint && rush test` pass at the root.
- `rush build --impacted-by @sample-fullstack/contracts` builds its contracts, api, web, infra – and nothing from `sample-api-only`.
- `git commit` with a bad message fails (commit-msg). `git push` runs `rush audit` when the lockfile changed (pre-push). A failing test is caught by `rush test` in CI.
- Run api + web. Playwright passes. `cdk synth` passes with zero nag errors.

**Gate fixtures.** Dropped (removed in PR #43; issue #28 closed as not planned). The plan had a table of bad changes that a gate must reject (for example `it.skip`, `any`, an edit to a gate file, a lowered coverage threshold, `git commit --no-verify`, `cdk deploy`, a stop with a failing test) and a script `scripts/gate-fixtures.sh` that ran them nightly. The script, the table, and `docs/standards/gate-fixtures.md` are gone. Gate strategy: to be rethought (owner, 2026-11-04).

---

## 12. Amendments (user, during build)

1. **npm scope `@vprprudhvi/`.** Names: `@vprprudhvi/tooling-<x>`, `@vprprudhvi/shared-<x>` (`packages/<x>`), `@vprprudhvi/<project>-<kind>` (`projects/<project>/<kind>`), `@vprprudhvi/platform-infra` (`platform/infra`). CODEOWNERS owner: `@vprprudhvi`.
2. **Lambda-first compute.** api = Fastify on Lambda (`@fastify/aws-lambda`) + API Gateway HTTP API. web = Next.js via OpenNext (CloudFront + S3 + Lambda).
3. **Platform infra** (`platform/infra`): one Cognito user pool, imported Route53 hosted zone, ACM wildcard cert. IDs go to SSM `/platform/<env>/...`. Project infra reads them via SSM helpers in `shared-cdk-constructs`, and makes its own Cognito app client, DNS records, Lambdas. No code imports `platform/infra`. Changes there are high risk.
4. **Single-maintainer repo.** GitHub blocks self-approval. Agents open PRs from a bot account / GitHub App. The 2-approval tier becomes 1 human + all automated reviews until a second maintainer exists.
5. **Orchestration.** Sonnet: code. Haiku: markdown. Main session: verify + small commits.
6. **Python + Go backends (occasional).** Dropped (removed in PR #43). The repo is TypeScript and JavaScript only. The sample `api-py` and `api-go`, the Python and Go CDK constructs, guides, skills, review templates, and ADR 0007 are deleted. Issues #17 (Go log redaction) and #26 (Opengrep rules for Python and Go) are closed as not planned.
7. **Bruno for API docs + tests; Playwright mandatory for web.**
   - Bruno collection per project: `projects/<name>/bruno/` (`bruno.json`, `environments/local.bru|dev.bru|staging.bru`, one folder per resource, one `.bru` per route). Secrets only as `{{process.env.X}}`; never in env files (gitleaks). Each request has `docs` block (purpose, auth, errors) and `tests`/`assert` blocks (status, error envelope shape, key fields).
   - Runner: `@usebruno/cli` (`bru run --env local --reporter-junit`), pinned in an autoinstaller or the project devDeps. Each api part's `_phase:e2e` starts the server on a free port (Fastify listen), runs the project's Bruno folder for that part, stops the server.
   - Gate `bruno-coverage` (in `check-gates.ts`). Dropped: removed in PR #43. The rule stays in CLAUDE.md rule 10: each route has a Bruno request with docs and assertions. A reviewer checks it.
   - Playwright: each `kind:web` project has `e2e/` with `@playwright/test` + `@axe-core/playwright`. `_phase:e2e` builds + starts Next (`next start`) and runs Playwright (chromium in PR; chromium+firefox+webkit nightly). Screenshots/trace on failure as CI artifacts.
   - Gate `playwright-coverage`. Dropped: removed in PR #43. The rule stays in CLAUDE.md rule 10: each page has a Playwright spec with `page.goto` and an axe check. A reviewer checks it.
   - Rush: new phase `_phase:e2e` (depends on self `_phase:build`), new command `e2e`, and `verify` includes it. `rush e2e` is manual: no hook and no CI job runs it since PR #43.
   - Anti-skip additions for Playwright and Bruno. Dropped: the anti-skip scan was removed in PR #43.
8. **OpenTelemetry end-to-end tracing.**
   - New shared package `packages/telemetry` (`@vprprudhvi/shared-telemetry`): one `initTelemetry({ serviceName })` for Node (OTel SDK, W3C tracecontext + baggage propagators, OTLP exporter, resource attrs `service.name`, `service.version`, `deployment.environment`, `cloud.*`), helpers `withSpan()`, `getTraceContext()`. Only this package imports `@opentelemetry/*` SDK packages (lint `no-restricted-imports`); app code may import `@opentelemetry/api` only via re-exports from shared-telemetry.
   - `shared-logger` (pino) injects `trace_id`, `span_id`, `trace_flags` into every log line (pino OTel mixin). Logs are JSON. 
   - Web: Next.js `instrumentation.ts` registers telemetry (server); browser fetch adds `traceparent` via `@opentelemetry/sdk-trace-web` + fetch instrumentation (sampled), so one trace spans browser → Next server → api.
   - API TS: `@fastify/otel` instrumentation; route spans named `<METHOD> <route>`; error spans record exceptions; response header `traceparent` echoed for debugging; error envelope `requestId` = trace id.
   - Lambda: ADOT Lambda layer (collector) added by the shared Lambda construct in `shared-cdk-constructs`; env `OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_PROPAGATORS=tracecontext,baggage,xray`; export to X-Ray + CloudWatch. API Gateway tracing on. Sampling: 100% non-prod, 10% prod + always errors (parent-based).
   - Local: `docker compose` with Jaeger (or otel-collector + Jaeger) for `rush e2e`/dev; `OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318`.
   - Checks: (a) lint: no `console`, no direct OTel SDK imports outside shared-telemetry; (b) Opengrep: logger calls without structured object, PII keys in span attributes; (c) tests: an api inject test asserts incoming `traceparent` is continued (same trace id in response + log line); a Playwright test asserts the api call carries `traceparent`; Bruno asserts response `traceparent` header exists; (d) cdk assertions: every Lambda has the ADOT layer + tracing active.
   - Docs: `docs/standards/observability.md` (span naming, attribute rules, no PII, log fields, sampling, how to find a trace).
9. **Hierarchical agent docs (table of contents style).**
   - Root `CLAUDE.md` (≤ 60 lines) = repo-wide conventions (the non-negotiable rules) + a routing table: "If you do X → read doc Y / use skill Z". No deep detail. `AGENTS.md` stays a symlink.
   - Nested `CLAUDE.md` (Claude loads them when working in that tree), each ≤ 60 lines, each links to docs/skills: `projects/CLAUDE.md` (project anatomy, kinds, contracts flow), `projects/<kind>` guides live in `docs/guides/{web,api,contracts,infra}.md` (the Python and Go guides were removed in PR #43); `platform/CLAUDE.md`; `packages/CLAUDE.md`; `tooling/CLAUDE.md` (high risk, human review); `docs/CLAUDE.md` (STE100 writing rules); `.github/CLAUDE.md` (high risk, human review).
   - Each nested file has an `AGENTS.md` symlink for non-Claude agents.
   - Detail moves to `docs/` (standards, guides) and skills; nothing from the current CLAUDE.md is lost.

---

## 13. Status at Wave 2 pause (2026-10-22, 18:30 CDT)

This section is a history snapshot. PR #43 (2026-11-04) removed the gate system, the Claude hooks, and the Python and Go code that this section lists. Those items are marked below.

**User instruction: do NOT start Wave 3 until the user says so.**

### Done (main, tree clean, 33 commits after 82e9388)

- Wave 1: docs, skills, agents, Rush foundation, tsconfig/ESLint/vitest/prettier/commitlint, security configs, git hooks, docs hierarchy, audit split, license policy.
- Wave 2:
  - Shared packages: result 1f7e4ee, telemetry 0b7b59e, logger 0aea4f1, flags 5e28715.
  - Contracts 9a1ee7e, 46dc66f. TS APIs 51f9afd, 87a1ae3. Web 1f6e0a2. Bruno 0fb077e, 599c0ec. api-py 477aa4f and api-go e26bc2e (both removed in PR #43). Jaeger 2e38a14. rush.json ddee99b. .gitignore 3916f30.
  - Git hook-lock fix ccf4b41 (orchestrator edit under plan, user to review).
  - User-approved gate edits (the gate code is removed in PR #43; `cbba49a` is a license exception that stays): cbba49a (caniuse-lite@1 named runtime license exception, expires 2027-10-22), 240f632 (security/detect-non-literal-fs-filename off for scripts/gates/lib/fs-io.mjs only), b4a1291 (pre-push runs bruno-coverage, playwright-coverage, anti-skip).
  - App fixes: 8fed9b0, 1e32bc1 (bounded Lambda span flush, 2 s), f248859 (case-insensitive redaction), 508bdfc (Go NaN sampler; Go removed in PR #43), 0f118fa (removed noqa).
  - Gate code (removed in PR #43): 2bd4b86 helpers, 83e91fe guard-bash/protect-gates/block-secrets, 4e76d8d anti-skip, 6ebd994 coverage gates, 30812db gate-integrity, 5e9c15b Stop/require-verify/edit hooks, 57ede5a hook wrappers + settings.pending.json (NOT active), 92506b5 gates.md + skills handoff + docs-sync test.
- Proof: cache-free rush verify 58 ops exit 0; later verify 70 ops exit 0; gate tests 675/675; audit pass A 201 deps 0 high, pass B 0 critical; license-check pass; anti-skip over 82e9388...HEAD pass (378 files). The gate tests and anti-skip are removed in PR #43.

### Decisions

- Coverage stays at lines/statements/functions 80, branches 75 (TS), 80 (py, go: removed in PR #43).
- 90% diff coverage = a SEPARATE task after everything is complete. Do not put it in Wave 3.
- Rush tags use `/` (project/<name>, kind/<kind>); Result failure helper is fail/Fail/isFail.

### Open follow-ups (fix as we go)

1. Dropped (removed in PR #43): gate-integrity misses `git reset` that moves HEAD back past a human gate commit.
2. Dropped (removed in PR #43): `cp -r fake/.claude .` or rsync could plant `.claude/state/last-verify.json`.
3. Dropped (removed in PR #43): anti-skip let a test with no assertion through.
4. Go api has no log redact list (Go removed in PR #43); TS redaction depth 3 levels; secrets in URL query strings (issue #17, closed as not planned).
5. Deferred: nonce-based CSP (web uses 'unsafe-inline'), Docker image digest pins, BOM/NEL title handling, sha256 object-format repos, py-collection-hook only in conftest/ini files (Python removed in PR #43).
6. Dropped (removed in PR #43): guard-bash was heuristic.
7. docs still mention `tag:project:<name>`, `docker-compose.otel.yml`, `instrumentation-client.ts` in places; check before Wave 3.
8. `rush change --verify` cannot run until a real origin remote exists.

### Wave 3 (when user resumes)

platform/infra (Cognito, Route53 import, ACM wildcard, SSM /platform/<env>/...), packages/cdk-constructs (Lambda construct with ADOT layer), projects/*/infra, CI workflows (ci, sast, deps, infra, claude-review, risk-classify, nightly, release, rollback; only `ci.yml` was built), gh-setup. Dropped in PR #43: check-gates, classify-risk, and Wave 4 (the gate fixtures script and the activation of settings.pending.json). Split agents by file ownership up front; builders verify with --only; one integrate verify; small review batches.
