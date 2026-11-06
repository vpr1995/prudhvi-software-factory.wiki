Moved from `docs/build/status.md` on 2026-10-30.

# Build status and resume guide

Last update: 2026-11-06. Current state: **Wave 3 in progress.** The software factory build (section 6) has steps 1 to 6 done. Step 7 (deploy on merge) is next. The latest change is PR #71 (`/work-ticket` skill and `spec-reviewer` agent). PRs #44 to #71 are listed in section 0. CI: `ci.yml` was rewritten in PR #51.

Read this file before you continue the build of this repo. It tells you what is done, what is open, and how to work on Wave 3 and the software factory. Items that PR #43 removed stay in the lists as history. They are marked "removed in PR #43" or "dropped". The Claude Code hooks came back in PRs #55, #65, and #66.

The owner started Wave 3 on 2026-10-22.

## 0. Latest changes (2026-11-04 to 2026-11-06)

Since 2026-11-05 the work is the software factory build (section 6). PRs #58 to #71 are in section 0.2. The factory design is [docs/designs/software-factory/design.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/designs/software-factory/design.md).

### 0.1 History: PR #43 removed gates and Python/Go (2026-11-04)

Repo owner decision on 2026-11-04: the gate system caused too much friction. PR: https://github.com/vpr1995/prudhvi-software-factory/pull/43.

Removed in PR #43:

- The gate system: `scripts/gates/**`, the `rush gates` command, `opengrep-changed.sh`, and the docs `gates.md` and `gate-fixtures.md`.
- All Claude Code hooks (`.claude/hooks`), `settings.pending.json`, and the edit-deny rules. This is history. Hooks came back as new, small scripts: the lint-on-edit hook (PR #55), the verify gate (PR #65), and the commit gate (PR #66). Deny rules came back in PR #57, PR #61 (`cdk deploy`), and PR #65 (the gate state folder). `platform/**`, `packages/**`, `tooling/**`, and `.github/**` stay high risk. A human reviews them.
- Python and Go support. The repo is TypeScript and JavaScript only.

### 0.2 Merged PRs since #43

| PR  | Change                                                                                               |
| --- | ---------------------------------------------------------------------------------------------------- |
| #44 | tsconfig guard: strict options stay in the shared presets                                            |
| #45 | Delete the dependency-cruiser config                                                                 |
| #46 | TypeScript 7 in projects and libraries                                                               |
| #47 | `eslint-config-prettier`: turn off rules that conflict with Prettier                                 |
| #48 | `createAppVitestConfig` for CDK app projects                                                         |
| #49 | `rush new --library`                                                                                 |
| #50 | `rush new --project` and `rush add-part`                                                             |
| #51 | CI: one job for each impacted project, `secrets.yml`, `workflow-lint`                                |
| #53 | Remove Opengrep, OSV-Scanner, and Checkov. Add the ESLint rule `local/no-secret-in-log`              |
| #54 | Knip                                                                                                 |
| #55 | Lint-on-edit hook for the agent. Coverage check on changed lines in CI                               |
| #56 | Issue form for tickets                                                                               |
| #57 | Bash deny rules in `.claude/settings.json`                                                           |
| #58 | Docs: align the docs, skills, and agents with the code                                               |
| #59 | Software factory design (`status: draft`)                                                            |
| #60 | Design: Cloudflare and AWS deploy targets                                                            |
| #61 | CI is the only deployer: agents never run `cdk deploy`. Git worktrees and CI checkouts are allowed (rule 13). `docs/designs/` is exempt from the "only what is implemented" rule |
| #62 | Doc lint in CI (`tooling/repo-checks/scripts/doc-lint.mjs`)                                          |
| #64 | Test guard in CI (`test-guard.mjs`). `ask` rules for edits of the guard, the workflows, and the settings |
| #65 | Verify gate for agent stops: `Stop` and `SubagentStop` hooks (`stop-gate.mjs`)                       |
| #66 | Commit gate for agent commits: `PreToolUse` hook on `Bash` (`stop-gate.mjs commit`)                  |
| #67 | `/brainstorm` skill and `lens-reviewer` agent                                                        |
| #68 | `/design` skill and the design template                                                              |
| #69 | `/design-review` skill and `design-reviewer` agent                                                   |
| #70 | `/plan-tickets` skill                                                                                |
| #71 | `/work-ticket` skill and `spec-reviewer` agent. `pre-pr` runs a spec pass first                      |

PR #52 is closed (a test of the CI matrix). Issue #63 is the build tracker (section 6). It is not a PR.

### 0.3 What runs now

| Where       | What runs                                                                                                                                                                                                                                                                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| pre-commit  | gitleaks scan of staged files, then lint-staged (Prettier and ESLint; actionlint, zizmor, and pinact on staged workflow files)                                                                                                                                                                                                                                                  |
| commit-msg  | commitlint                                                                                                                                                                                                                                                                                                                                                                      |
| pre-push    | `rush audit`, only when `common/config/rush/pnpm-lock.yaml` changed since the merge base with `origin/main`                                                                                                                                                                                                                                                                     |
| CI          | `ci.yml`, pull requests only, any target branch. It runs again when a label is added or removed. The diff is the PR head against the merge base with the target. Job `plan`: `rush check`, the tsconfig check, doc lint (PR #62), the test guard (PR #64), `rush audit` when the lockfile changed (it installs only then), and the list of impacted projects. Job `project` (one for each impacted project, installs through the `repo-setup` action): build `--to`, then lint, typecheck, test, coverage on changed lines (at least 80%), and e2e, each `--only`. Job `knip` (whole repo). Job `workflow-lint` (actionlint, zizmor, pinact). Job `ci-result` (required). |
| CI          | Test guard (`tooling/repo-checks/scripts/test-guard.mjs`): fails a PR that deletes a test file, removes `it` or `test` calls, adds `.skip` or `.only`, adds `eslint-disable` or `@ts-ignore`, lowers a threshold, or changes a check config. With the `risk:high` label each finding is a warning. CI runs the guard from the base commit, so a PR cannot weaken the guard that checks it. |
| CI          | Doc lint (`tooling/repo-checks/scripts/doc-lint.mjs`): fails when a tracked Markdown file links to a missing file, names a missing path in a code span, or names an unknown Rush command. A file in `docs/designs/` is scanned only when its front matter has `status: implemented`. |
| CI          | `secrets.yml`: gitleaks over the PR commits (required check `gitleaks`).                                                                                                                                                                                                                                                                                                        |
| CI          | `warm-cache.yml`: on push to `main` and by hand. It saves the build caches.                                                                                                                                                                                                                                                                                                     |
| Claude Code | `.claude/settings.json` rules. Deny: hook skip (`--no-verify`, `git commit -n`), force push, `cdk deploy`, `cdk destroy`, `npm`, `pnpm`, and `yarn` installs, reads of `.env`, `~/.aws`, and `~/.ssh`, and edits and Bash commands that name the gate state folder under `.claude`. Ask: edits of `tooling/repo-checks`, `.github/workflows`, `.github/actions`, and the settings files (PR #64). |
| Claude Code | Hook `tooling/eslint-config/scripts/lint-on-edit.mjs` (PostToolUse on `Edit`, `Write`, `MultiEdit`; PR #55). It runs ESLint and tsc for the project of the edited file. It reports only and never blocks. |
| Claude Code | Verify gate (`tooling/repo-checks/scripts/stop-gate.mjs`, PR #65). Hooks: `PostToolUse` (edit tools and `Bash`), `PostToolUseFailure` (`Bash`), `PreToolUse` (`Bash`, snapshot), `Stop`, and `SubagentStop`. It records the source files that each agent edits, and the proof of a passing `rush test` or `rush verify` (file hashes). `Stop` and `SubagentStop` block while an edited source file has no proof. The gate runs no tests itself. The main session can defer with `stop-gate.mjs defer "<reason>"`. The owner sees the reason. |
| Claude Code | Commit gate (`stop-gate.mjs commit`, `PreToolUse` on `Bash`, PR #66). It denies `git commit` while a staged source file has no passing `rush typecheck` or `rush verify` for its staged content. Lint stays in the pre-commit git hook. |

Writer subagents run one at a time. Only read-only subagents run in parallel. The owner can turn off both gates with `FACTORY_STOP_GATE=off` in the shell or the user settings. The repo settings do not hold it. Detail: [commands.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/guides/commands.md).

CI does not deploy yet (section 6, step 7). CI does not run `cdk synth`. cdk-nag runs inside the infra unit tests (`Template.fromStack` and validations). `rush verify` and `rush e2e` are still the local check: run `rush verify` by hand before a PR and keep the output. `rush change --verify` is a manual step. CI does not run it.

### 0.4 GitHub state

- One open issue: #63, the software factory build tracker. Issues #16 to #31 and #35 to #42 are closed as not planned. #33 and #34 are closed as completed. New work uses the issue form ([ticket.yml](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/ISSUE_TEMPLATE/ticket.yml), PR #56). See [[Ticket Workflow]].
- The `main` ruleset: pull request required. Required checks `ci-result` and `gitleaks`, with the branch up to date. Deletion and force push are blocked. No required approvals, no code-owner rule, no thread-resolution rule, no linear-history rule, no merge queue. Merge, squash, and rebase are allowed. No bypass actors. The owner applied it by hand.
- The repo is public. CodeQL (default setup), secret scanning, and push protection are on.
- The GitHub environment `prod` exists and is limited to `main`. It holds no Cloudflare secret yet (section 6, step 7).
- Labels: `risk:low`, `risk:medium`, `risk:high`, `agent:ready`, `agent:in-progress`, `needs-human`, and `blocked`. The labels `lint-exception`, `test-removal`, `large-pr`, and `go` were deleted on 2026-11-05.

## 1. Sources of truth

| What                    | Where                                                                                                                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Plan of record          | [[Plan]]                                                                                                                                                                                                      |
| This resume guide       | This wiki page                                                                                                                                                                                                |
| Tasks                   | GitHub Issues and the Project board: https://github.com/users/vpr1995/projects/2 (repo vpr1995/prudhvi-software-factory).                                                                                     |
| Code and decisions      | Git history on `main`, and [docs/adr](https://github.com/vpr1995/prudhvi-software-factory/tree/main/docs/adr)                                                                                                 |
| Commands and CI         | [commands.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/guides/commands.md) and [ci.yml](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/workflows/ci.yml).      |
| Rules for a ticket      | [[Definition of Done]] and [[Ticket Workflow]]                                                                                                                                                                |
| Software factory design | [design.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/designs/software-factory/design.md). Build tracker: issue #63.                                                                 |

## 2. How the build works

### 2.1 Roles

- The main session is the orchestrator. It plans, delegates, verifies each claim with real output, and commits.
- Opus agents do the hard work (hooks, security, architecture). Sonnet agents write code. Haiku agents write Markdown.
- Writer subagents run one at a time. Only read-only subagents (reviewers, lenses, research) run in parallel. Reasons: Rush runs one command at a time, and the verify gate (section 0.3) tracks the files of each writer.
- Fresh-context reviewer agents and skeptic agents check the work. A skeptic must reproduce a failure with a real command. The reviewer agents run locally only.
- A subagent cannot stop while its edited source files have no passing `rush test`. The main session cannot stop either, unless it defers and tells the owner why.
- After 3 failed review rounds on one item, stop and ask the owner (root `CLAUDE.md`, rule 12).
- Agent PRs use the owner's own GitHub user. There is no bot account. The owner reviews and merges each PR. GitHub does not enforce this.

### 2.2 Rules for commits

- Make small commits with one meaning each. Use Conventional Commits. Body lines must be 100 characters or less.
- End each commit message with the attribution lines that the session gives.
- Commit only through the git hooks. Never use `--no-verify`. An agent commit also passes the commit gate (a typecheck proof for each staged source file).
- Each bug fix gets its own `fix(...)` commit and a test that fails before the fix.
- Changes to `platform/**`, `packages/**`, `tooling/**`, and `.github/**` need the owner's review.

### 2.3 Commands

- Run Rush only through `node common/scripts/install-run-rush.js <cmd>`. The global `rush` is old. The verify gate gives credit for a Rush test only when the Rush command is the last command of the Bash call.
- Full check: `node common/scripts/install-run-rush.js verify`. For no build cache, set `RUSH_BUILD_CACHE_ENABLED=0`.
- Add a dependency with `rush add -p <pkg>` from the project folder. No human approval is needed when `rush audit` passes. If the audit fails, stop and ask the owner.
- Only one Rush command can run at a time. Do not let two agents run Rush at the same time.

### 2.4 Lessons from Waves 1 and 2

- Split agent work by file ownership before you start. Two agents must not edit the same file.
- Builders check their own part with `verify --only <package>`. Run one full verify at integration.
- One agent with many serial tasks is slow. Split the tasks when the files do not overlap.
- Keep review rounds bounded. Give skeptics a fixed list of pass criteria, not an open bug hunt.
- The root `.gitignore` ignores every `lib/` folder. A new source folder named `lib` needs an un-ignore line. Before a commit, run `git status --short --untracked-files=all <folder>` and `git check-ignore -v` on new folders. Verify passes on files that git does not track.
- Work in small chunks: one agent builds one chunk, the orchestrator re-runs the check and commits, then sends the next chunk.

## 3. What is done

### 3.1 Wave 1: foundation, docs, skills (done)

- Rush 5.181.0, pnpm 10.34.7, Node 24.11.1. Phases: `_phase:build`, `_phase:lint`, `_phase:typecheck`, `_phase:test`, `_phase:e2e`. Commands: `build`, `rebuild`, `lint`, `typecheck`, `test`, `e2e`, `verify`, `prettier`, `commitlint`, `license-check`, `audit`, `knip`, `new`, `add-part`.
- Tooling: `tooling/tsconfig`, `tooling/eslint-config`, `tooling/vitest-config`, `tooling/templates`, `tooling/repo-checks`, Prettier, commitlint, lint-staged, Knip.
- Security configs: gitleaks, audit-ci (split: runtime high, all-deps critical), license allowlist (strict runtime list, tooling-only list), ESLint security rules and the local rule `local/no-secret-in-log`, and actionlint, zizmor, and pinact for workflow files. Opengrep, OSV-Scanner, and Checkov were removed in PR #53.
- Git hooks: `pre-commit`, `commit-msg`, `pre-push`, `prepare-commit-msg`, `post-checkout`, `post-merge`.
- Docs: root and nested `CLAUDE.md` (table of contents), standards, guides, ADR 0001 to 0006 and 0008 to 0011, REVIEW files, runbooks, CODEOWNERS, PR template.
- Skills (`.claude/skills/*`): `api-docs`, `bug-hunt`, `e2e-verify`, `explain-area`, `implement-feature`, `incident-to-eval`, `new-api-route`, `new-cdk-construct`, `new-web-page`, `pr-description`, `pre-pr`, `scaffold`, `use-platform-resource`, `verify`. Agents: `.claude/agents/{fresh-reviewer,security-reviewer,infra-reviewer}`. Wave 1 had these. The factory build added more (section 6, and [[Plan]] section 4).

### 3.2 Wave 2: code (done)

| Area                                                  | Commits                                          |
| ----------------------------------------------------- | ------------------------------------------------ |
| Shared packages: `result`, `telemetry`, `logger`, `flags` | `1f7e4ee`, `0b7b59e`, `0aea4f1`, `5e28715`   |
| Contracts and Fastify API on Lambda (`projects/sample`)   | `9a1ee7e`, `46dc66f`, `51f9afd`, `87a1ae3`   |
| Next.js web with Playwright and axe                   | `1f6e0a2`                                        |
| Bruno collections                                     | `0fb077e`, `599c0ec`                             |
| Local Jaeger, Rush registration, `.gitignore`         | `2e38a14`, `ddee99b`, `3916f30`                  |
| App bug fixes (bounded span flush, redaction)         | `8fed9b0`, `1e32bc1`, `f248859`                  |
| Git hooks call autoinstaller binaries                 | `ccf4b41`                                        |

The gate code, the hook wrappers, and the Python and Go APIs were also built in Wave 2. PR #43 removed them.

### 3.3 Owner decisions

| Decision                                                                                                                                                                                                                                                                                         | Where                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| Rush.js, Next.js, Fastify, GitHub Actions, AWS CDK, Lambda first                                                                                                                                                                                                                                 | [[Plan]]                                   |
| npm scope `@vprprudhvi/`                                                                                                                                                                                                                                                                         | [[Plan]]                                   |
| Audit: split runtime and dev policy                                                                                                                                                                                                                                                              | commit `6c5b2c6`                           |
| Licenses: extra licenses for tooling only                                                                                                                                                                                                                                                        | commit `6d74f28`                           |
| `caniuse-lite@1` is a named runtime license exception (expires 2027-10-22)                                                                                                                                                                                                                       | `cbba49a`                                  |
| Coverage thresholds: lines 80, branches 75, functions 80, statements 80. CI also checks that tests run at least 80% of the changed lines of each project (since PR #55).                                                                                                                          | `tooling/vitest-config`, PR #55            |
| Single-package projects: one `package.json` for each project. Layout: `bin/`, `lib/` (CDK), `src/contracts`, `src/api`, `web/`, `bruno/`.                                                                                                                                                         | ADR 0010 (`edd2627`, `fcd311a`, `8dfece4`) |
| Two projects: `projects/sample` (every part) and `projects/national-parks-tracker`. `projects/sample` replaces `sample-fullstack` and `sample-api-only`.                                                                                                                                           | ADR 0010                                   |
| Environments: `local` and `prod` only. One AWS account and one user pool (platform deploys only `prod`). One Cognito app client for each environment.                                                                                                                                            | ADR 0011 (`9e2db15`, `8ac6749`)            |
| AWS region: `us-east-1` only. `platform/infra` has no Route53 zone and no ACM certificate. Projects use the default API URL.                                                                                                                                                                      | Wave 3                                     |
| CDK bundles the Lambda code at synth with `NodejsFunction`. No custom bundler. Shared construct: `TracedNodeFunction`. Unit tests turn bundling off.                                                                                                                                               | Wave 3, owner 2026-10-22                   |
| API gateway: HTTP API. No catch-all route (`{proxy+}`, `$default`). Each route (method + path) is written by hand in the project CDK stack. A route has the JWT authorizer unless the stack marks it public. Routes are not built from the OpenAPI spec. The Zod contracts and `dist/openapi.json` stay. | Wave 3, owner 2026-10-22                   |
| No Swagger UI and no docs Lambda. The Zod OpenAPI spec (`dist/openapi.json`) and the Bruno collection are the API documentation.                                                                                                                                                                  | Wave 3, owner 2026-10-22                   |
| TS and JS unit tests live in `test/` at the package root and mirror the source path (`test/api/...`, `test/web/...`, `test/infra/...`). Playwright stays in `web/e2e/`.                                                                                                                            | Wave 3, owner 2026-10-22                   |
| `ci.yml` runs only on pull requests. The diff is the PR head against the merge base with the target branch. It runs one job for each impacted project (PR #51).                                                                                                                                   | PR #8, PR #51                              |
| Imports stay as they are: `module: NodeNext`, ESM, relative imports with the `.js` extension. The `.ts` extension change is cancelled.                                                                                                                                                            | Wave 3, owner 2026-10-22                   |
| cdk-nag findings that cannot be met go in one acknowledgments file for each stack (cdk-nag 3 `Validations.of().acknowledge`), with a reason. The owner approves each entry. Examples: 2 IAM5 in `TracedFunctionBase`, APIG4 in the sample stack, COG8 and COG2 in the platform stack.              | Wave 3                                     |
| Versions: `aws-cdk-lib` 2.273.0, `aws-cdk` 2.1145.0, `constructs` 10.8.1, `cdk-nag` 3.0.2, TypeScript ~7.0.2 (PR #46). There is no release-age rule (owner, 2026-10-25).                                                                                                                         | Wave 3, PR #46                             |
| 2026-11-04: remove the gate system, the Claude hooks, and Python and Go support. The hooks came back as small scripts (PRs #55, #65, #66).                                                                                                                                                        | PR #43, PRs #55, #65, #66                  |
| 2026-11-05: one deploy rule (root `CLAUDE.md` rule 4): never `--no-verify`, force push, `cdk deploy`, or `cdk destroy`. Agents do not deploy. The owner deploys (PR #61). | Root `CLAUDE.md` rule 4                    |
| 2026-11-05: no bot account. Agent PRs use the owner's GitHub user. The owner reviews and merges each PR by convention. CODEOWNERS marks the paths for the owner's review. The ruleset enforces no approval count.                                                                                  | Ruleset, CODEOWNERS                        |
| 2026-11-05: risk labels `risk:low`, `risk:medium`, `risk:high`. The agent sets one on each PR. The label is for the reviewer. Nothing reads it.                                                                                                                                                    | [[Ticket Workflow]]                        |
| 2026-11-05: dependency rule. Add with `rush add -p <pkg>`. No human approval when `rush audit` passes. If the audit fails, stop and ask the owner.                                                                                                                                                  | Root `CLAUDE.md`                           |
| 2026-11-05: the reviewer agents run locally only. The owner starts each ticket by hand. This wiki shows only what the code does.                                                                                                                                                                   | This file, [[Plan]]                        |
| 2026-11-05: designs live in `docs/designs/<slug>/` and can describe future work. Doc lint skips a design until it has `status: implemented`. Plans stay out of the wiki and out of other docs.                                                                                                     | PR #61, design section 7                   |
| 2026-11-05: git worktrees and CI checkouts are allowed (rule 13). Copies outside git stay banned.                                                                                                                                                                                                   | PR #61, root `CLAUDE.md` rule 13           |
### 3.4 Facts that differ from the first plan

- Rush tags: `project/<name>` for a project, `shared` for `packages/*`, `tooling` for `tooling/*`, and `platform` for `platform/infra`. Rush does not allow a colon.
- The Result failure helper is `fail`, `Fail`, `isFail`. The lint rules reject the name `err`.
- The local compose file is `docker-compose.yml`. It runs Jaeger.
- Browser tracing is a small traced `fetch` in `shared-telemetry/browser`.
- Web security headers and CSP are set in `projects/sample/web/proxy.ts` for each request. `script-src` keeps `'unsafe-inline'`.
- `projects/national-parks-tracker` is a static Next.js site. Its CDK stack holds one placeholder resource and no hosting.
- Markdown is not in `.lintstagedrc.cjs` and CI has no Prettier step. No step fails on a Markdown edit.
- No project imports `@vprprudhvi/shared-flags` yet.

## 4. Open follow-ups

Only open facts about the code stay here. Items that PR #43 or the owner dropped are in the History section of [[Plan]].

1. `projects/sample/web/e2e/home.spec.ts:27` (axe check after a note is saved) failed once in CI (run 40264530454, attempt 1): axe found no `<title>`. The rerun passed. Root cause unknown. CI runs e2e for each project since PR #51, so the flake can show again.
2. Logger redaction stops at depth 3 (`REDACTION_DEPTH` in `packages/logger/src/redact.ts`). The logger does not redact URL query strings.
3. `projects/national-parks-tracker` has no hosting. Its stack holds a placeholder resource. The map shows a faint tile seam on high-density phones (a Leaflet issue).
4. `rush change --verify` is a manual step. CI does not run it.
5. Confirmed bug, fix in its own PR: the skills `verify`, `e2e-verify`, `pre-pr`, and `pr-description` write files under the gate state folder in `.claude`. `.claude/settings.json` denies Bash commands and edits that name this folder (PR #65). An agent that follows these skills hits the deny rule.
6. Confirmed side fixes (tracker #63, "Side fixes"):
   - `@opennextjs/aws` is a devDependency of `projects/sample`. No code uses it. `knip.jsonc` ignores it with a comment.
   - `REVIEW.md` fails `prettier --check`.
   - `platform/CLAUDE.md` (and `docs/guides/repo-overview.md`, `docs/standards/risk-tiers.md`, ADR 0006) name an imported Route53 hosted zone and an ACM wildcard certificate. `platform/infra/lib/platform-stack.ts` has neither (its header comment says so).
   - `projects/sample/src/api/lambda.ts` has static imports of `./config.js` and `./server.js`. `docs/guides/api.md` and `docs/standards/observability.md` say `lambda.ts` loads the server with a dynamic `await import('./server.js')` after `initTelemetry`.
   - `docs/onboarding.md` tells the reader to run `brew install gitleaks`. `scripts/security/install-tools.mjs` installs a pinned gitleaks binary (v8.28.0). The two notes differ.

7. Confirmed bug: the `verify` skill earns no gate proof. It runs `rush verify --impacted-by git:origin/main` with a redirect and `; echo` after it. The gates give no credit for a git-ref selector or for a command after Rush (`tooling/repo-checks/scripts/lib/stop-gate-command.mjs`, `docs/guides/commands.md`). The commit gate then denies the commit. Fix with item 5.
8. Doc drift: design section 6.6 says doc lint catches a missing script, skill, or agent. `doc-lint.mjs` checks only links, inline-code paths, and Rush commands. The design has `status: draft`, so doc lint skips it.
9. Doc drift: the `pr-description` skill and the label table in [[Ticket Workflow]] say nothing reads the `risk:*` label. CI passes the labels to the test guard: `risk:high` turns its findings into warnings (`docs/standards/risk-tiers.md`).

## 5. Wave 3 (in progress)

The owner started Wave 3 on 2026-10-22.

How to resume:

1. Read this file, [[Plan]], and the root `CLAUDE.md`.
2. Run `git status` and `git log --oneline -5`. The tree must be clean.
3. Run `node common/scripts/install-run-rush.js install`, then `node common/scripts/install-run-rush.js verify`. It must pass.
4. Move the issue of each task to In progress on the [board](https://github.com/users/vpr1995/projects/2) as the work starts.

Wave 3 scope and state:

| Task id               | Work                                                                                                                                                                                                                                                                | State                                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `w3-platform-cognito` | `platform/infra`: one Cognito user pool with Google sign-in (secret in Secrets Manager `/platform/<env>/cognito/google-oauth`, created by the owner), a Cognito prefix domain, and the SSM parameters under `/platform/<env>/cognito/...`.                           | Done. No Route53 zone and no ACM certificate.                                                          |
| `w3-project-infra`    | `packages/cdk-constructs` (Lambda construct with the ADOT layer, tracing on, SSM read helpers, HTTP API, project Cognito app client) and `projects/sample/bin` + `lib` (API Gateway HTTP API, Lambda, own Cognito app client). cdk-nag and assertion tests.          | Done. The sample stack has no web hosting.                                                             |
| `w3-ci`               | `.github/workflows`: `ci.yml`, `secrets.yml`, `warm-cache.yml`, and the `repo-setup` action. Actions pinned by SHA. Least-privilege permissions.                                                                                                                       | Done. These are the only workflows.                                                                    |

Wave 3 rules:

- Follow root `CLAUDE.md` rule 4: agents never run `cdk deploy` or `cdk destroy`.
- Split the work by file ownership. Writer subagents run one at a time. Only read-only subagents run in parallel.
- Each builder runs `verify --only` for its own packages. The orchestrator runs one full verify at integration.
- Use a bounded review: one review per area, then skeptics with fixed pass criteria.

The three Wave 3 tasks are done. The software factory build (section 6) is the current work.

## 6. Software factory build

The factory turns an idea into a merged change through gates where the owner decides. Design: [docs/designs/software-factory/design.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/designs/software-factory/design.md) (pipeline in section 5, stages in section 6, build order in section 8, decision log in section 10). Tracker: issue #63. One PR for each step.

| Step | Work                                                                                                              | State | PRs                |
| ---- | ----------------------------------------------------------------------------------------------------------------- | ----- | ------------------ |
| 1    | Rule changes, doc lint in CI, test guard in CI                                                                    | Done  | #61, #62, #64      |
| 2    | Verify gate (`Stop` and `SubagentStop` hooks) and commit gate (`PreToolUse` hook)                                 | Done  | #65, #66           |
| 3    | `/brainstorm` skill and the `lens-reviewer` agent (8 lenses)                                                      | Done  | #67                |
| 4    | `/design` skill with its template, and `/design-review` skill with the `design-reviewer` agent (5 stages)         | Done  | #68, #69           |
| 5    | `/plan-tickets` skill                                                                                             | Done  | #70                |
| 6    | `/work-ticket` skill, `spec-reviewer` agent, spec pass in `pre-pr`                                                | Done  | #71                |
| 7    | Deploy on merge (Cloudflare and AWS targets)                                                                      | Next  |                    |
| 8    | `/drift-report` and a weekly run                                                                                  | Open  |                    |
| 9    | Stryker mutation tests on changed files                                                                           | Open  |                    |
| 10   | Phase 2 runner (`claude-code-action`)                                                                             | Open  |                    |

The design itself came in PRs #59 and #60 (`status: draft`).

Step 7 state: the GitHub environment `prod` exists and is limited to `main`. The owner still adds `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` to it. No deploy workflow exists. CI does not deploy.

The pipeline for an M or L feature is in [[Ticket Workflow]], section "Designed work". Small fixes skip the design stages.
