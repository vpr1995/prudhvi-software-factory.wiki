Moved from `docs/build/plan.md` on 2026-10-30. Rewritten on 2026-11-05 to describe the current repo. Updated on 2026-11-06 (PRs #58 to #71).

# Plan: Agent-Safe Rush Monorepo

This page is the plan of record. It describes what the repo is today. The repo docs hold the detail: [docs/](https://github.com/vpr1995/prudhvi-software-factory/tree/main/docs). The live resume guide is [[Status]]. The original plan facts that changed are in the History section at the end.

## Context

The repo `vpr1995/prudhvi-software-factory` is a Rush monorepo (TypeScript, AWS CDK). The default branch is `main`. Agents write most of the code. Humans do not read each diff. The repo uses the layered flow from the article "Solving code review at Anthropic":

1. The agent verifies its work before the PR (`rush verify`, the `verify` skill).
2. Reviewer agents run locally on the diff (`pre-pr`, `bug-hunt`, `/security-review`).
3. CI runs on each PR. The checks `ci-result` and `gitleaks` are required.
4. The owner reviews and merges each PR. CODEOWNERS marks the paths that need the owner's review.
5. Feature flags come from `packages/flags`.
6. A revert PR is the rollback ([rollback runbook](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/runbooks/rollback.md)).

Stack:

- Monorepo tool: **Rush.js** 5.181.0 with pnpm 10.34.7. Node 24.11.1.
- Layout: `projects/<name>/` (one Rush project for each product), `packages/*` (shared code), `platform/infra` (shared AWS resources), `tooling/*`.
- Web: **Next.js**. API: **Fastify** on Lambda. Infrastructure: **AWS CDK**, Lambda first. Language: TypeScript ~7.0.2 only.
- CI: GitHub Actions. Tasks: GitHub Issues ([[Ticket Workflow]]).

## 1. Repo layout

```
.claude/
  settings.json            # permission rules and hooks (section 3)
  skills/                  # project skills (section 4)
  agents/                  # read-only reviewer agents
.github/
  workflows/               # ci.yml, secrets.yml, warm-cache.yml
  actions/repo-setup/      # shared job setup
  ISSUE_TEMPLATE/          # ticket.yml issue form
  CODEOWNERS
  pull_request_template.md
projects/
  sample/                  # every part: src/contracts, src/api, web, bin + lib (CDK), bruno
  national-parks-tracker/  # static Next.js site and a stub CDK app
packages/                  # shared, project-neutral code
  cdk-constructs/          # Lambda, HTTP API, SSM read helpers, project Cognito client
  flags/  logger/  result/  telemetry/
platform/
  infra/                   # shared AWS resources (Cognito user pool, SSM parameters)
tooling/
  eslint-config/  tsconfig/  vitest-config/  templates/
  repo-checks/             # doc lint, test guard, verify gate, commit gate
common/
  config/rush/             # rush configs, command-line.json, pnpm-lock
  git-hooks/               # pre-commit, commit-msg, pre-push and more
  autoinstallers/          # lint-staged, commitlint, security tools, knip
evals/reviewer/            # incident cases for the reviewer
scripts/                   # git hook, security, and quality scripts
CLAUDE.md  REVIEW.md  AGENTS.md -> CLAUDE.md symlink
docs/  (adr/, standards/, guides/, runbooks/, templates/, designs/)
rush.json
```

Rush project names use the npm scope `@vprprudhvi/`: `tooling-<x>`, `shared-<x>` (`packages/<x>`), `<project>` (`projects/<project>`), and `platform-infra`.

Rush tags: `project/<name>` for a project, `shared` for `packages/*`, `tooling` for `tooling/*`, and `platform` for `platform/infra`. Rush does not allow a colon in a tag.

A project is one Rush project with one `package.json` ([ADR 0010](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/adr/0010-single-package-projects.md)). A part is a folder, never a package. All parts are optional: `src/contracts` and `src/api` (with `bruno/`), `web/`, and `bin/` + `lib/` (CDK app). `rush new --project <name>` makes a bare project. `rush add-part --project <name> --part <node|web|infra>` adds a part. `rush new --library <name>` makes a shared package. The [scaffold skill](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.claude/skills/scaffold/SKILL.md) covers these commands.

Only `packages/*` have `shouldPublish: true`. Projects, `platform/infra`, and tooling do not publish. `rush change --verify` is a manual step. CI does not run it.

Import rules (enforced by `eslint-plugin-boundaries` in `tooling/eslint-config`):

- `web` imports its own `src/contracts` and `packages/*`. Never `src/api`.
- `src/api` imports its own `src/contracts` and `packages/*`. Never `web`.
- `src/contracts` imports only `zod`.
- `bin` and `lib` import `src/contracts` (types only) and `packages/cdk-constructs`.
- A project never imports another project. Shared code goes in `packages/*`.
- `packages/*` never import from `projects/*`.
- No code imports `platform/infra`. Projects read its values through SSM.

Next.js uses shared packages through built `dist` output ([ADR 0003](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/adr/0003-shared-packages-built-to-dist.md)).

The full rules are in [repo-overview.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/guides/repo-overview.md) and [projects/CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/projects/CLAUDE.md).

## 2. Standards (TypeScript only)

### 2.1 TypeScript (`tooling/tsconfig`)

- Shared presets: `base.json`, `library.json`, `node.json`, `web.json`.
- Strict options: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noPropertyAccessFromIndexSignature`, `verbatimModuleSyntax`, `noFallthroughCasesInSwitch`, `useUnknownInCatchVariables`, `noImplicitReturns`, `noUnusedLocals`, `noUnusedParameters`.
- ESM only. `module: NodeNext`. Relative imports use the `.js` extension.
- CI runs `tooling/tsconfig/scripts/check-tsconfigs.mjs` (PR #44). Strict options stay in the shared presets.

### 2.2 ESLint flat config (`tooling/eslint-config`)

- Base: `typescript-eslint` strict and stylistic type-checked rules. Run with `--max-warnings 0`.
- Plugins: `boundaries`, `import-x`, `unicorn`, `sonarjs`, `security`, `no-unsanitized`, `promise`, `jsdoc`, `@eslint-community/eslint-comments` (each disable needs a description), `react`, `react-hooks`, `jsx-a11y`, `@next/eslint-plugin-next` (web), `n` (api), and `playwright` (e2e).
- Local rules (`local/*`): `no-secret-in-log`, `todo-with-issue`, `zod-schema-naming`.
- Key rules: `no-explicit-any`, `ban-ts-comment`, `no-floating-promises`, `no-console`, `max-lines`, `max-depth`, `max-params`, `import-x/no-cycle`, `import-x/no-default-export`, and a cognitive-complexity limit.
- Prettier rules that conflict with ESLint are off (PR #47).

### 2.3 Format and commits

- Prettier and ESLint run on staged files through lint-staged (`rush prettier`).
- Conventional Commits through commitlint. Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `build`, `perf`, `revert`. The header has at most 100 characters.
- Branch name: `<type>/<short-kebab>` ([git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md)).

### 2.4 Coding conventions

The source is [coding-conventions.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/coding-conventions.md). Each rule names a tool that enforces it. A rule with no tool is in `REVIEW.md`, so the reviewer agent checks it. Main points:

- Zod contracts in `src/contracts` are the single source of the API shape. Input is validated at the boundary.
- Domain functions return `Result` (`packages/result`, helper `fail`). Throw only for bugs.
- Config is read only in `config.ts`.
- Log only with `@vprprudhvi/shared-logger`. Each line carries trace ids. Never log secrets or personal data.
- Put each new user-visible behavior behind a flag from `packages/flags`. No project imports `shared-flags` yet.
- Each bug fix adds a test that fails before the fix. Each PR changes one thing.

A change to the conventions doc needs the owner's review (CODEOWNERS).

### 2.5 Tests

- Vitest for all TypeScript code. Unit tests sit in `test/` at the package root and mirror the source path. Playwright specs sit in `web/e2e/`.
- Coverage thresholds in `tooling/vitest-config`: lines 80, branches 75, functions 80, statements 80. CI also checks that tests run at least 80% of the changed lines of each project (`diff-coverage.js`, PR #55).
- API: `fastify.inject()` tests and contract tests. Each route has a Bruno request with docs and assertions.
- Web: Testing Library for components. Each page has a Playwright spec with `page.goto` and an axe check. Playwright runs Chromium and keeps the trace on failure.
- Infra: CDK assertions (`Template.fromStack`) and cdk-nag (AwsSolutions pack). A nag error fails the test.
- Never skip, delete, or weaken a test, a lint rule, or a threshold (root `CLAUDE.md` rule 2).

Source: [testing.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/testing.md).

---

## 2A. Git hooks (`common/git-hooks/`)

Rush copies the hooks to `.git/hooks` on `rush install`. Tools come from autoinstallers.

| Hook                           | Runs                                                                                                                              | Blocks when     |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| `pre-commit`                   | gitleaks on staged files, then lint-staged: Prettier and ESLint, and actionlint, zizmor, and pinact on staged workflow files      | Any step fails  |
| `prepare-commit-msg`           | Adds the branch ticket id to the message, if present                                                                              | Never blocks    |
| `commit-msg`                   | commitlint                                                                                                                        | Bad format      |
| `pre-push`                     | `rush audit`, only when `common/config/rush/pnpm-lock.yaml` changed since the merge base with `origin/main`                       | The audit fails |
| `post-checkout` / `post-merge` | If the lockfile changed: print "run `rush install`"                                                                               | Never blocks    |

`--no-verify` skips git hooks. Root `CLAUDE.md` rule 4 forbids it, and `.claude/settings.json` denies it.

---

## 2B. Security checks

The source is [security.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/security.md). Rule: use only open-source tools that run locally and in CI with no paid license.

| Control                | Tool                                                                                        | Git hook                    | CI                                         |
| ---------------------- | ------------------------------------------------------------------------------------------- | --------------------------- | ------------------------------------------ |
| Secret scan            | gitleaks (`.gitleaks.toml`), pinned by `scripts/security/install-tools.mjs`                  | pre-commit                  | `secrets.yml` (required check `gitleaks`)  |
| Secret scan, GitHub    | Secret scanning and push protection (repo settings)                                         | No                          | GitHub                                     |
| SAST                   | CodeQL default setup (repo settings). ESLint security rules and `local/no-secret-in-log`      | pre-commit (ESLint)         | GitHub code scanning, `rush lint`          |
| IaC scan               | cdk-nag in the infra unit tests                                                             | No                          | `rush test`                                |
| Dependency audit       | audit-ci (`audit-ci.jsonc`). Pass A: runtime, high. Pass B: all, critical.                   | pre-push, on lockfile change | `ci.yml` job `plan`, on lockfile change   |
| License check          | license-checker with `tooling/license-allowlist.json`                                       | No (`rush license-check`)   | No                                         |
| Workflow supply chain  | pinact (actions pinned by SHA), zizmor, actionlint                                          | pre-commit (staged files)   | `ci.yml` job `workflow-lint`               |
| Unused code and deps   | Knip (`knip.jsonc`)                                                                         | No                          | `ci.yml` job `knip`                        |
| Install scripts        | `onlyBuiltDependencies` allowlist. No release-age rule (owner, 2026-10-25).                 | No                          | `rush install`                             |

Dependencies: add with `rush add -p <pkg>`. No human approval is needed when `rush audit` passes. If the audit fails, stop and ask the owner. The repo is public. Dependabot security updates are on.

Allowlists and rule files (`.gitleaks.toml`, `.github/zizmor.yml`, `audit-ci.jsonc`, `tooling/license-allowlist.json`, `tooling/eslint-config/**`) need the owner's review. An agent does not add an allowlist entry.

---

## 3. Claude Code settings (`.claude/settings.json`)

- Allow: the Rush wrapper (`node common/scripts/install-run-rush.js`), `git status`, `git diff`, `git log`, `git show`, and `gh pr view`.
- Deny: hook skip (`--no-verify`, `git commit -n`), force push, `cdk deploy`, `cdk destroy`, `npm`, `pnpm`, and `yarn` installs, reads of `.env*`, `~/.aws/**`, and `~/.ssh/**`, and edits and Bash commands that name the gate state folder under `.claude` (gitignored).
- Ask: edits of `tooling/repo-checks/**`, `.github/workflows/**`, `.github/actions/**`, and the settings files.
- Hooks:

| Hook                                                                  | Script                                                  | What it does                                                                                                                                                       |
| --------------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PostToolUse` on `Edit`, `Write`, `MultiEdit` (PR #55)                | `tooling/eslint-config/scripts/lint-on-edit.mjs`        | Runs ESLint and tsc for the project of the edited file. It reports findings and never blocks.                                                                      |
| `PostToolUse` on edit tools and `Bash`, `PostToolUseFailure` on `Bash` | `tooling/repo-checks/scripts/stop-gate.mjs`             | Records the source files that each agent changes. Records the proof of a passing `rush test` or `rush verify` (file hashes).                                       |
| `Stop`, `SubagentStop` (PR #65)                                       | `stop-gate.mjs`                                         | Verify gate. Blocks the stop while an edited source file has no proof. It runs no tests. The main session can defer with `stop-gate.mjs defer "<reason>"`.        |
| `PreToolUse` on `Bash` (PR #66)                                       | `stop-gate.mjs snapshot`, then `stop-gate.mjs commit`   | The snapshot stores file hashes before a command. The commit gate denies `git commit` while a staged source file has no passing `rush typecheck` or `rush verify`. |

- A gate error blocks the stop (or denies the commit) and shows the error. A hook timeout (10 seconds) lets the command go on. The owner turns both gates off with `FACTORY_STOP_GATE=off` in the shell or the user settings. The repo settings do not hold this variable. Detail: [commands.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/guides/commands.md).
- Writer subagents run one at a time. Only read-only subagents run in parallel.
- Deploy rule: root `CLAUDE.md` rule 4. Agents never run `cdk deploy`. Agents test locally. The owner deploys.
- The agent shows real `rush verify` output before it says "done" (rule 1). The verify gate checks only that a passing `rush test` covers each edited source file.

---

## 4. Skills and agents

### 4.1 Skills (`.claude/skills/<name>/SKILL.md`)

Core skills (14):

| Skill                   | Purpose                                                                                                                                         |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `implement-feature`     | The main flow: read CLAUDE.md and REVIEW.md, plan, write a failing test, write code, run `verify`, run `pre-pr`, open the PR                    |
| `verify`                | Run build, lint, typecheck, test, and e2e for changed projects. Run `cdk synth` for changed infra. Show the real output                          |
| `e2e-verify`            | Run `rush e2e`, run the Bruno collections, check Playwright traces, run `cdk synth` and a read-only `cdk diff` for infra                         |
| `pre-pr`                | Up to 3 review rounds before a PR. Each round: a spec pass (`spec-reviewer`), then `bug-hunt`, then the built-in simplify, code-review, and security-review |
| `bug-hunt`              | Spawn the `fresh-reviewer` agent on the diff. Find the root cause and the bug class                                                              |
| `pr-description`        | Write the PR body: Summary, Linked issue, Testing, Risk tier, How to revert, Feature flag                                                        |
| `scaffold`              | Make a shared package, a bare project, or add a part (`rush new`, `rush add-part`)                                                               |
| `new-api-route`         | Zod schema, pure domain function, Fastify route, inject tests, Bruno request                                                                     |
| `new-web-page`          | Next.js page, component tests, Playwright spec with axe                                                                                          |
| `new-cdk-construct`     | Construct, assertion tests, cdk-nag clean                                                                                                        |
| `use-platform-resource` | Read a platform value from SSM. Ask for a new platform resource                                                                                  |
| `api-docs`              | Read, search, and extend the Bruno collection                                                                                                    |
| `explain-area`          | Write an explainer for one slice of code in `docs/explainers/`                                                                                   |
| `incident-to-eval`      | Turn a revert or incident into a case in `evals/reviewer/`                                                                                       |

Factory skills (5, 19 skills in all) for an M or L feature (the owner starts each one by hand; see [[Ticket Workflow]], section "Designed work"):

| Skill           | Purpose                                                                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `brainstorm`    | Turn an idea into an agreed `docs/designs/<slug>/brief.md`. Ask open questions, run 8 `lens-reviewer` agents in parallel, record an owner decision for each finding |
| `design`        | Write `docs/designs/<slug>/design.md` from the brief and `template.md`, section by section with the owner. EARS requirements with R-IDs                      |
| `design-review` | Run 5 read-only `design-reviewer` agents (comprehension, critic, code fit, readiness, consistency). The owner decides each finding. Open the design PR       |
| `plan-tickets`  | Split a merged design into one parent issue and one sub-issue for each task. Score each task. The owner approves all text before the issues exist            |
| `work-ticket`   | Work one ticket (`/work-ticket <n>`): check it is ready, claim it, branch, run `implement-feature`, watch CI, stop at the caps. Never merges                |

### 4.2 Agents (`.claude/agents/`)

All six agents are read-only and run locally. They never deploy.

- `fresh-reviewer`: gets only the diff, CLAUDE.md, and REVIEW.md. It gives file and line evidence.
- `security-reviewer`: auth, input validation, secrets, and IAM in CDK.
- `infra-reviewer`: IAM least privilege, stateful resources, cost, and `cdk diff` replacements.
- `lens-reviewer` (PR #67): reviews a brief through one lens. It has no Bash tool.
- `design-reviewer` (PR #69): reviews a draft design for one stage.
- `spec-reviewer` (PR #71, Opus): checks that each Acceptance item of an issue has code and a test in the diff that fails without it, and that no test or value is faked. `pre-pr` runs it first in each round.

---

## 5. CI (GitHub Actions)

Actions are pinned by SHA. Each workflow sets least-privilege `permissions:`. The workflows are in `.github/workflows`:

- `ci.yml`: pull requests only, any target branch. It runs again when a label is added or removed. The diff is the PR head against the merge base with the target.
  - Job `plan`: `rush check`, the tsconfig check, doc lint (`tooling/repo-checks/scripts/doc-lint.mjs`, PR #62), the test guard (`test-guard.mjs`, PR #64), `rush audit` when the pnpm lockfile changed, and the list of impacted projects.
  - Job `project`: one job for each impacted project. It builds with `--to`, then runs lint, typecheck, test, the coverage check on changed lines, and e2e, each with `--only`. It sets up through the `repo-setup` action.
  - Job `knip`: Knip on the whole repo.
  - Job `workflow-lint`: actionlint, zizmor, and pinact.
  - Job `ci-result`: the required check. It passes only when the other jobs pass.
- `secrets.yml`: gitleaks over the PR commits. The required check is `gitleaks`.
- `warm-cache.yml`: on push to `main` and by hand. It saves the build caches.

Doc lint fails when a tracked Markdown file links to a missing file, names a missing path in a code span, or names an unknown Rush command. A file in `docs/designs/` is scanned only when its front matter has `status: implemented`.

The test guard fails a PR that deletes a test file, removes `it` or `test` calls, adds `.skip` or `.only`, adds `eslint-disable` or `@ts-ignore`, lowers a coverage threshold, or changes a check config (lint, test, type, knip, commit, audit, the guard, the workflows). With the `risk:high` label each finding is a warning. CI runs the guard from the base commit, so a PR cannot weaken the guard that checks it.

CI does not run `cdk synth`. cdk-nag runs inside the infra unit tests. The `verify` skill runs `cdk synth` for infra changes. CI does not deploy. Agents never deploy (root `CLAUDE.md` rule 4).

---

## 6. Review paths

CODEOWNERS (single owner, `@vpr1995`) marks the paths for the owner's review. High-risk paths: `platform/**`, `packages/**`, `tooling/**`, and `.github/**`. Medium-risk paths: `projects/*/bin/**` and `projects/*/lib/**`. See [risk-tiers.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/risk-tiers.md).

The agent sets one label on each PR: `risk:low`, `risk:medium`, or `risk:high` (the highest tier that matches a changed path). The label is for the reviewer. Nothing reads it.

Other controls:

1. ESLint: no `any`, no `ts-ignore`, no focused or skipped tests, and each disable needs a description.
2. The ruleset has no bypass actors.

---

## 7. GitHub settings (the owner applied them by hand)

The `main` ruleset:

- A pull request is required. Required checks: `ci-result` and `gitleaks`. The branch must be up to date.
- Deletion and force push are blocked.
- No required approvals, no code-owner rule, no thread-resolution rule, no linear-history rule, no merge queue. Merge, squash, and rebase are allowed. No bypass actors.
- There is no bot account. Agent PRs use the owner's GitHub user. The owner reviews and merges each PR. GitHub does not enforce this.

Repo settings: public repo, CodeQL default setup, secret scanning, push protection, and Dependabot security updates. Labels: `risk:low`, `risk:medium`, `risk:high`, `agent:ready`, `agent:in-progress`, `needs-human`, `blocked`.

---

## 8. Docs (STE100 style)

- Root `CLAUDE.md` (about 70 lines): rules, a routing table, and commands. Nested `CLAUDE.md` files for `projects/`, `platform/`, `packages/`, `tooling/`, `docs/`, and `.github/`. Each has an `AGENTS.md` symlink.
- `REVIEW.md` (root), `projects/<name>/REVIEW.md`, `platform/REVIEW.md`, and templates in `docs/templates/` for api, web, and infra.
- `docs/standards/` (rules), `docs/guides/` (how to work in one part), `docs/adr/` (decisions: 0001 to 0006 and 0008 to 0011), `docs/runbooks/rollback.md`, and `docs/onboarding.md`.
- `.github/pull_request_template.md` and the issue form `.github/ISSUE_TEMPLATE/ticket.yml`.
- `docs/designs/<slug>/` holds the brief and the design of an M or L feature. A design can describe future work. Doc lint scans a design only when it has `status: implemented`. The software factory design is `docs/designs/software-factory/design.md`.
- Plan, status, and ticket rules live in this wiki, not in `docs/`.

---

## 9. Article to artifact map

| Article practice                                       | Artifact                                                                                       |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| Agent runs tests, build, and lint before the PR        | `verify` skill, `rush verify`                                                                  |
| Fresh-context diff review                              | `fresh-reviewer` agent, `bug-hunt` skill (local)                                               |
| Bug-hunt, simplify, and e2e skills                     | `pre-pr`, `e2e-verify`                                                                         |
| Hooks run linters while the agent edits                | `lint-on-edit.mjs` PostToolUse hook                                                            |
| Hooks check the agent before it stops or commits       | Verify gate (`Stop`, `SubagentStop`) and commit gate (`PreToolUse`), `stop-gate.mjs`           |
| Tests and checks stay in place                         | Test guard in CI (`test-guard.mjs`)                                                            |
| Docs match the code                                    | Doc lint in CI (`doc-lint.mjs`)                                                                |
| Spec review of the diff                                | `spec-reviewer` agent, first pass of `pre-pr`                                                  |
| CLAUDE.md and REVIEW.md                                | Root and per-area files                                                                        |
| Fix recurring flags at the source                      | `incident-to-eval` skill, lint rules                                                           |
| Required CI                                            | `ci.yml` (`ci-result`), `secrets.yml` (`gitleaks`)                                             |
| Security review                                        | `security-reviewer` agent and `/security-review` (local), CodeQL                               |
| SAST, secrets, licenses, dependency audit              | Section 2B                                                                                     |
| Checks before commit and push                          | Git hooks, section 2A                                                                          |
| PR template (testing, revert)                          | `pull_request_template.md`, `pr-description` skill                                             |
| Risk tiers                                             | `risk-tiers.md`, the `risk:*` label that the agent sets                                        |
| Always-human paths                                     | CODEOWNERS                                                                                     |
| Feature flags                                          | `packages/flags` (env and JSON providers)                                                      |
| Fast rollback                                          | Revert PR ([rollback runbook](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/runbooks/rollback.md), step C) |
| Round cap                                              | `pre-pr` skill (3 rounds), `work-ticket` skill (CI cap), root `CLAUDE.md` rule 12              |
| Incidents become evals                                 | `evals/reviewer/`                                                                              |

---

## 10. Build waves

1. **Wave 1: foundation, docs, skills.** Done. Rush, tooling, git hooks, security configs, docs, skills, agents.
2. **Wave 2: code.** Done. Shared packages, the sample project (contracts, Fastify API, Next.js web, Bruno, Playwright), local Jaeger.
3. **Wave 3: platform, infra, CI.** In progress (owner go-ahead 2026-10-22). Done so far: `platform/infra` (Cognito user pool with Google sign-in, SSM parameters), `packages/cdk-constructs`, the sample CDK app, and the three workflows. See [[Status]] section 5.
4. **Software factory build.** In progress. Steps 1 to 6 are done: rules, doc lint and test guard in CI, the verify gate and commit gate, and the skills `brainstorm`, `design`, `design-review`, `plan-tickets`, and `work-ticket`. Step 7 (deploy on merge) is next. Design: [docs/designs/software-factory/design.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/designs/software-factory/design.md). State: [[Status]] section 6.

After the waves 1 and 2, the owner removed the gate system (PR #43). Later PRs #44 to #71 are in [[Status]] section 0.

---

## 11. Verification

- `node common/scripts/install-run-rush.js install` then `verify` pass at the root. `verify` runs build, lint, typecheck, test, and e2e.
- `rush build --impacted-by <project>` builds that project and what depends on it.
- A commit with a bad message fails at `commit-msg`. A push runs `rush audit` when the lockfile changed.
- `rush e2e` runs Playwright and the Bruno collection for each project that has them. `cdk synth` passes with zero nag errors.
- CI runs the same checks on each PR for the impacted projects.

---

## 12. Owner decisions

1. **npm scope `@vprprudhvi/`.** Names: `@vprprudhvi/tooling-<x>`, `@vprprudhvi/shared-<x>`, `@vprprudhvi/<project>`, `@vprprudhvi/platform-infra`. CODEOWNERS owner: `@vpr1995`.
2. **Lambda-first compute.** API: Fastify on Lambda (`@fastify/aws-lambda`) behind an API Gateway HTTP API. No catch-all route. Each route is written by hand in the project stack, with the JWT authorizer unless the stack marks it public. Web: Next.js. The sample web runs locally. No stack deploys a web site.
3. **Platform infra** (`platform/infra`): one Cognito user pool with Google sign-in. Its ids go to SSM `/platform/<env>/...`. Project infra reads them through SSM helpers in `shared-cdk-constructs` and makes its own Cognito app client. No code imports `platform/infra`. Changes there are high risk. Region: `us-east-1` only. There is no Route53 zone and no ACM certificate.
4. **Environments:** `local` and `prod` only ([ADR 0011](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/adr/0011-local-and-prod-environments.md)). One AWS account. Platform deploys only `prod`.
5. **Single maintainer.** No bot account. Agent PRs use the owner's GitHub user. The owner reviews and merges each PR. GitHub enforces no approval count.
6. **Deploy rule.** Root `CLAUDE.md` rule 4: never `--no-verify`, `git push --force`, `cdk deploy`, or `cdk destroy`. Agents do not deploy. The owner deploys.
7. **Orchestration.** The main session plans, delegates, verifies, and commits. Opus does hard work (security, architecture). Sonnet does normal features, tests, and reviews. Haiku does Markdown and mechanical edits. Writer subagents run one at a time. Only read-only subagents run in parallel.
8. **TypeScript and JavaScript only.**
9. **Bruno for API docs and tests. Playwright for web.**
   - Bruno collection in `projects/<name>/bruno/`: `bruno.json`, `environments/local.bru`, one folder for each resource, one `.bru` file for each route. Each request has a `docs` block and `assert` or `tests` blocks. Secrets are read as `{{process.env.X}}`.
   - `scripts/e2e.mjs` starts the built API on a free port, runs `bru run`, and stops the server. `_phase:e2e` runs it.
   - Playwright (`@playwright/test`, `@axe-core/playwright`): Chromium only. Specs sit in `web/e2e/`.
   - `_phase:e2e` is never cached. `verify` includes it. `e2e-verify` has no dev stack.
10. **OpenTelemetry tracing** ([ADR 0009](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/adr/0009-opentelemetry-tracing.md)).
    - `@vprprudhvi/shared-telemetry`: `initTelemetry`, `withSpan`, `getTraceContext`, and a small traced `fetch` for the browser. Only this package imports the OpenTelemetry SDK packages.
    - `@vprprudhvi/shared-logger` (pino) adds `trace_id`, `span_id`, and `trace_flags` to each log line. It redacts known secret keys down to depth 3.
    - The sample API uses `@fastify/otel`. The sample Lambda flushes spans inline in `src/api/lambda.ts`, with a 2 second limit.
    - `TracedNodeFunction` in `shared-cdk-constructs` adds the ADOT collector layer and turns tracing on. Sampling: parent-based, 100% outside prod, 10% in prod.
    - Local: `docker-compose.yml` runs Jaeger. Set `OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318`.
    - Rules: [observability.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/observability.md).
11. **Hierarchical agent docs.** Root `CLAUDE.md` is a table of contents. Nested `CLAUDE.md` files hold area rules. Detail lives in `docs/` and skills.
12. **Dependencies.** `rush add -p <pkg>`. No human approval when `rush audit` passes. If it fails, stop and ask the owner.
13. **Reviewer agents run locally only.** The owner starts each ticket by hand (`/work-ticket <n>`).
14. **Designs can describe future work.** Only `docs/designs/` is exempt from the rule that docs show only what the code does. Git worktrees and CI checkouts are allowed (rule 13 bans only copies outside git). CI is the only prod deployer.

---

## 13. Current state

Wave 3 is in progress (owner go-ahead 2026-10-22). The software factory build has steps 1 to 6 done. Step 7 (deploy on merge) is next. The latest change is PR #71 (2026-11-06). One issue is open: #63, the build tracker. New work uses the issue form. The build state, the merged PRs, and the open facts are in [[Status]]. The factory design is [docs/designs/software-factory/design.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/designs/software-factory/design.md).

---

## History

Facts of the original plan (2026-10-22) that changed:

- **Sample projects.** The plan had `sample-fullstack` and `sample-api-only`, each with separate `contracts`, `web`, `api`, and `infra` packages. They became one `projects/sample` with one package ([ADR 0010](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/adr/0010-single-package-projects.md)). `projects/national-parks-tracker` was added.
- **Names.** `@shared/*` became `@vprprudhvi/shared-*`. The tags `project:<name>` and `kind:<kind>` became `project/<name>`, `shared`, `tooling`, and `platform`.
- **Environments.** `dev`, `staging`, and `prod` became `local` and `prod` ([ADR 0011](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/adr/0011-local-and-prod-environments.md)). A staged release flow was not built.
- **Gates (PR #43, 2026-11-04).** The gate system, all Claude hooks (new small hooks came back, see Hooks below), the Stop hook, the anti-skip scan, the gate fixtures, and the gate-file protection were removed. Python and Go support (sample `api-py` and `api-go`, their CDK constructs, guides, skills, and ADR 0007) was removed.
- **Security tools.** Opengrep, OSV-Scanner, and Checkov were removed in PR #53. TruffleHog, njsscan, cfn-lint, and Scorecard were never set up. The dependency-cruiser config was deleted in PR #45. The 90 percent diff-coverage idea became the 80 percent changed-line check (PR #55).
- **Workflows.** The plan listed `sast.yml`, `deps.yml`, `infra.yml`, `claude-review.yml`, `risk-classify.yml`, `nightly.yml`, `release.yml`, `rollback.yml`, and `scorecard.yml`. They were not built. Only `ci.yml`, `secrets.yml`, and `warm-cache.yml` exist.
- **Other items not built.** Stryker mutation tests, the `check-gates` and `classify-risk` scripts, `scripts/gh-setup.sh`, the GitHub merge queue, OpenNext web deploy, Route53 and ACM resources, snapshot tests for stacks, and the branch-name CI check.
- **Review rules.** The plan had a bot account (GitHub App) for agent PRs and tiered approval counts (0, 1, 2). The owner dropped both. The agent sets a `risk:*` label. The owner reviews and merges.
- **Labels.** `lint-exception`, `test-removal`, `large-pr`, and `go` were deleted on 2026-11-05.
- **Hooks.** The plan had Claude hooks for session start, prompt context, and the Stop hook. PR #43 removed all hooks. Small new hooks came back: lint-on-edit (PR #55), the verify gate on `Stop` and `SubagentStop` (PR #65), and the commit gate on `PreToolUse` (PR #66). There are no session-start or prompt-context hooks. Deny rules came back in PRs #57, #61, and #65.
- **Wave 4.** The gate fixtures script and the activation of `.claude/settings.pending.json` were dropped.
