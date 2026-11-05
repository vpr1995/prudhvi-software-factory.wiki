Moved from `docs/build/status.md` on 2026-10-30.

# Build status and resume guide

Last update: 2026-11-04. Current state: **Wave 3 in progress.** The latest change is PR #43 (2026-11-04): the gate system and the Python and Go support are removed (section 0). CI: `ci.yml` is live (PR #8, rewritten in PR #43).

Read this file before you continue the build of this repo. It tells you what is done, what is open, and how to start Wave 3. Items that PR #43 removed stay in the lists as history. They are marked "removed in PR #43" or "dropped".

The owner started Wave 3 on 2026-10-22.

## 0. Latest change: gates and Python/Go removed (2026-11-04, PR #43)

Repo owner decision on 2026-11-04: the gate system caused too much friction. **Gate strategy: to be rethought (owner, 2026-11-04).** PR: https://github.com/vpr1995/prudhvi-software-factory/pull/43 (branch `chore/remove-gates`, commit `e94328b`).

Removed in PR #43:

- The gate system: `scripts/gates/**` (anti-skip, check-gates, coverage gates, gate fixtures, gate tests, `local-gates.sh`, `gate-files.json`, dependency checks, `synth-changed`, risk classifier), the `rush gates` command, `opengrep-changed.sh`, and the docs `gates.md` and `gate-fixtures.md`.
- All Claude Code hooks (`.claude/hooks`: protect-gates, guard-bash, require-verify, stop-gate, post-edit, typecheck-project, session-start, prompt-context, block-secrets, post-bash), `settings.pending.json`, and the edit-deny rules. An agent can edit any file. `platform/**`, `packages/**`, `tooling/**`, and `.github/**` stay high risk. A human reviews them.
- Python and Go support. The repo is TypeScript and JavaScript only. Deleted: the sample `api-py` and `api-go`, `TracedPythonFunction` and `TracedGoFunction`, the Python and Go guides, skills and review templates, and ADR 0007.

What runs now:

| Where      | What runs                                                                                                                                                                    |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| pre-commit | gitleaks scan of staged files, then lint-staged (Prettier, ESLint)                                                                                                           |
| commit-msg | commitlint                                                                                                                                                                   |
| pre-push   | `rush audit`, only when `common/config/rush/pnpm-lock.yaml` changed since the merge base with `origin/main`                                                                  |
| CI         | `ci.yml`, pull requests only, any target branch. The diff is the PR head against the merge base with the target. Steps: install, `rush check`, `rush build --from`, `rush lint` and `rush test --impacted-by`, and `rush audit` when the lockfile changed. |

CI does not run typecheck, e2e, `cdk synth`, Opengrep, or coverage gates. `rush verify` and `rush e2e` are manual. Run `rush verify` by hand before a PR and keep the output.

GitHub issues closed as not planned because of PR #43: #17 (Go log redaction), #19 (90 percent diff coverage), #26 (Opengrep rules for Python and Go), #28 (gate fixtures in CI), #29 (gate-file exemption for new projects), #30 (speed up the local gates), #31 (cdk diff gate for `platform/infra`). Issue #27 (nightly audit) and issue #16 (Stop hook output) were closed later in the backlog reset.

**Backlog reset (owner, 2026-11-04):** all open issues are closed as not planned: #16, #18, #21 to #25, #27, #35 to #42. New issues replace them. The issue references below are history.

## 1. Sources of truth

| What                                                               | Where                                                                                             |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Approved plan (sections 1 to 12) and the pause status (section 13) | [[Plan]]. The original file is `~/.claude/plans/i-want-to-build-inherited-starfish.md`. |
| This resume guide                                                  | `docs/build/status.md`                                                                            |
| Tasks | GitHub Issues and the Project board: https://github.com/users/vpr1995/projects/2 (repo vpr1995/prudhvi-software-factory). |
| Code and decisions                                                 | Git history on `main`, and `docs/adr/`                                                            |
| Commands and CI | [commands.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/guides/commands.md) and `.github/workflows/ci.yml`. The old gate list (`gates.md`) is removed in PR #43. |

## 2. How the build works

### 2.1 Roles

- The main session is the orchestrator. It plans, delegates, verifies each claim with real output, and commits.
- Sonnet agents write code (and wrote the gates, removed in PR #43). Haiku agents write Markdown.
- Fresh-context reviewer agents and skeptic agents check the work. A skeptic must reproduce a failure with a real command.
- After 3 failed review rounds on one item, stop and ask the owner (root `CLAUDE.md`, rule 13).

### 2.2 Rules for commits

- Make small commits with one meaning each. Use Conventional Commits. Body lines must be 100 characters or less.
- End each commit message with the attribution lines that the session gives.
- Commit only through the git hooks. Never use `--no-verify`.
- Each bug fix gets its own `fix(...)` commit and a test that fails before the fix.
- A gate-file change needed the owner (history). Gate files are removed in PR #43. Changes to `platform/**`, `packages/**`, `tooling/**`, and `.github/**` still need a human review.

### 2.3 Commands

- Run Rush only through `node common/scripts/install-run-rush.js <cmd>`. The global `rush` is old.
- Full check: `node common/scripts/install-run-rush.js verify`. For no build cache, set `RUSH_BUILD_CACHE_ENABLED=0`.
- Gate commands (`test-impacted.mjs`, gate lint, coverage gates, anti-skip, gate integrity): removed in PR #43.
- Only one Rush command can run at a time. Do not let two agents run Rush at the same time.

### 2.4 Lessons from Waves 1 and 2

- Split agent work by file ownership before you start. Two agents must not edit the same file.
- Builders check their own part with `verify --only <package>`. Run one full verify at integration.
- One agent with many serial tasks is slow. Split the tasks when the files do not overlap.
- Keep review rounds bounded. Give skeptics a fixed list of pass criteria, not an open bug hunt.
- Wave 2 history: the anti-skip scan found a `# noqa` comment that an agent added. The scan is removed in PR #43.
- The root `.gitignore` ignores every `lib/` folder. A new source folder named `lib` needs an un-ignore line. Before a commit, run `git status --short --untracked-files=all <folder>` and `git check-ignore -v` on new folders. Verify passes on files that git does not track.
- Work in small chunks: one agent builds one chunk, the orchestrator re-runs the check and commits, then sends the next chunk.

## 3. What is done

### 3.1 Wave 1: foundation, docs, skills (done)

- Rush 5.181.0, pnpm 10.34.7, Node 24.11.1. Phases: `_phase:build`, `_phase:lint`, `_phase:typecheck`, `_phase:test`, `_phase:e2e`. Commands: `build`, `rebuild`, `lint`, `typecheck`, `test`, `e2e`, `verify`, `prettier`, `commitlint`, `license-check`, `audit`.
- Tooling: `tooling/tsconfig`, `tooling/eslint-config`, `tooling/vitest-config`, Prettier, commitlint, lint-staged.
- Security configs: gitleaks, Opengrep rules, audit-ci (split: runtime high, all-deps critical), license allowlist (strict runtime list, tooling-only list).
- Git hooks: `pre-commit`, `commit-msg`, `pre-push`, `prepare-commit-msg`, `post-checkout`, `post-merge`. PR #43 cut `pre-commit` to gitleaks and lint-staged, and `pre-push` to `rush audit` on a lockfile change.
- Docs: root and nested `CLAUDE.md` (table of contents), standards, guides, ADR 0001 to 0008 (ADR 0007 is removed in PR #43), REVIEW files, runbooks, CODEOWNERS, PR template.
- Skills and agents (the Python and Go skills are removed in PR #43): `.claude/skills/*`, `.claude/agents/{fresh-reviewer,security-reviewer,infra-reviewer}`.

### 3.2 Wave 2: code (done)

| Area                                                                       | Commits                                                          |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Shared packages: `result`, `telemetry`, `logger`, `flags`                  | `1f7e4ee`, `0b7b59e`, `0aea4f1`, `5e28715`                       |
| Contracts (sample-fullstack, sample-api-only)                              | `9a1ee7e`, `46dc66f`                                             |
| Fastify APIs on Lambda                                                     | `51f9afd`, `87a1ae3`                                             |
| Next.js web with Playwright and axe                                        | `1f6e0a2`                                                        |
| Bruno collections                                                          | `0fb077e`, `599c0ec`                                             |
| Python API (Powertools) and Go API (removed in PR #43)                                         | `477aa4f`, `e26bc2e`                                             |
| Local Jaeger, Rush registration, `.gitignore`                              | `2e38a14`, `ddee99b`, `3916f30`                                  |
| App bug fixes (bounded span flush, redaction, Go NaN (Go: removed in PR #43), no `noqa`)           | `8fed9b0`, `1e32bc1`, `f248859`, `508bdfc`, `0f118fa`            |
| Gate scripts (removed in PR #43)                                                               | `2bd4b86`, `83e91fe`, `4e76d8d`, `6ebd994`, `30812db`, `5e9c15b` |
| Hook wrappers and pending settings (never active; removed in PR #43)                            | `57ede5a`                                                        |
| Gate table, skills handoff, docs-sync test (removed in PR #43)                                 | `92506b5`                                                        |
| Git hooks call autoinstaller binaries (orchestrator edit, owner to review) | `ccf4b41`                                                        |
| Owner-approved gate edits (`cbba49a` is a license exception that stays; `240f632` and `b4a1291` changed gate code that PR #43 removed)                                                  | `cbba49a`, `240f632`, `b4a1291`                                  |

Proof at the pause:

- `rush verify` with no build cache: 58 operations, exit 0. After the round 3 fixes: 70 operations, exit 0.
- Gate tests: 675 of 675 pass (the gate tests are removed in PR #43).
- `rush audit`: pass A (runtime, high) 201 dependencies, 0 high. Pass B (all, critical) 0 critical.
- `rush license-check`: pass.
- Anti-skip (removed in PR #43) over `82e9388...HEAD`: pass, 378 files.

### 3.3 Owner decisions

| Decision                                                                                                                                                                                                                                                                                                                                                                   | Where                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Rush.js, Next.js, Fastify, GitHub Actions, AWS CDK, Lambda first                                                                                                                                                                                                                                                                                                           | plan sections 1 to 12                      |
| npm scope `@vprprudhvi/`                                                                                                                                                                                                                                                                                                                                                   | plan section 12.1                          |
| Audit: split runtime and dev policy                                                                                                                                                                                                                                                                                                                                        | commit `6c5b2c6`                           |
| Licenses: extra licenses for tooling only                                                                                                                                                                                                                                                                                                                                  | commit `6d74f28`                           |
| `caniuse-lite@1` is a named runtime license exception (expires 2027-10-22)                                                                                                                                                                                                                                                                                                 | `cbba49a`                                  |
| `security/detect-non-literal-fs-filename` is off for `scripts/gates/lib/fs-io.mjs` only (history: the file is removed in PR #43)                                                                                                                                                                                                                                                                                    | `240f632`                                  |
| `pre-push` ran the coverage gates and anti-skip (history: replaced in PR #43; `pre-push` now runs `rush audit` on a lockfile change)                                                                                                                                                                                                                                                                                                                           | `b4a1291`                                  |
| Coverage stays at 80 lines, statements, functions and 75 branches (TS), 80 (Python, Go: removed in PR #43)                                                                                                                                                                                                                                                                                    | this file                                  |
| The 90 percent diff-coverage check was a separate task after all waves. Dropped: issue #19 closed as not planned (PR #43).                                                                                                                                                                                                                                                                                | this file                                  |
| Single-package projects: one `package.json` for each project. Layout: `bin/`, `lib/` (CDK), `src/contracts`, `src/api`, `src/api-py` and `src/api-go` (both removed in PR #43), `web/`, `bruno/`.                                                                                                                                                                                                      | ADR 0010 (`edd2627`, `fcd311a`, `8dfece4`) |
| One sample project, `projects/sample`, with every part. It replaces `sample-fullstack` and `sample-api-only`.                                                                                                                                                                                                                                                              | ADR 0010 (`edd2627`, `fcd311a`, `8dfece4`) |
| AWS region: `us-east-1` only. One wildcard certificate serves CloudFront and the HTTP API.                                                                                                                                                                                                                                                                                 | Wave 3                                     |
| CDK bundles the Lambda code at synth with the CDK constructs: `NodejsFunction` (TS). No custom bundler. Shared construct: `TracedNodeFunction`. (`GoFunction`, `PythonFunction`, `TracedGoFunction` and `TracedPythonFunction` are removed in PR #43.) Unit tests turn bundling off. Supersedes the `Code.fromAsset` decision. | Wave 3, owner 2026-10-22                   |
| API gateway: HTTP API. No catch-all route (`{proxy+}`, `$default`). Each route (method + path) is written by hand in the project CDK stack. A route has the JWT authorizer unless the stack marks it public. Routes are not built from the OpenAPI spec. The Zod contracts and `dist/openapi.json` stay (the Python and Go codegen is removed in PR #43).                                           | Wave 3, owner 2026-10-22                   |
| No Swagger UI and no docs Lambda. The Zod OpenAPI spec (`dist/openapi.json`) and the Bruno collection are the API documentation.                                                                                                                                                                                                                                           | Wave 3, owner 2026-10-22                   |
| Python 3.14 everywhere: Lambda runtime, `.python-version`, mypy, ruff. Dropped: Python support is removed in PR #43.                                                                                                                                                                                                                                                                                                     | Wave 3, owner 2026-10-22                   |
| Alpha CDK packages pinned to the `aws-cdk-lib` version (`2.273.0-alpha.0`). Dropped: the Lambda alpha packages are removed in PR #43. `PythonFunction` needs Docker for a real synth. Unit tests skip bundling.                                                                                                                                                                                                                      | Wave 3                                     |
| TS and JS unit tests live in `test/` at the package root and mirror the source path (`test/api/...`, `test/web/...`, `test/infra/...`). Playwright stays in `web/e2e/`. (Python and Go test rules: removed in PR #43. The `test-location` check was part of the gate system and is removed in PR #43.)                                                                                                    | Wave 3, owner 2026-10-22                   |
| CI waits (superseded on 2026-10-25, see the next row; gates and Claude hooks are removed in PR #43). First every gate runs and works on the local machine (Claude hooks, git hooks, Rush phases), with gate fixtures as proof. CI workflows start after that, to avoid integration problems.                                                                                                                                                                          | Wave 3, owner 2026-10-22                   |
| CI starts now (2026-10-25). It replaces the 2026-10-22 note "CI waits". `ci.yml` runs only on pull requests and checks only the diff with `main`.                                                                                                                                                                                                                          | PR #8                                      |
| Imports stay as they are: `module: NodeNext`, ESM, relative imports with the `.js` extension. Extension-free imports need Bundler resolution or CommonJS output; the owner keeps the current setup. The `.ts` extension change is cancelled.                                                                                                                               | Wave 3, owner 2026-10-22                   |
| cdk-nag rules that cannot be met go in one acknowledgments file for each stack (cdk-nag 3 `Validations.of().acknowledge`), with a reason. The owner approves each entry. Approved: 2 IAM5 in `TracedFunctionBase` (X-Ray `Resource: *`, log streams).                                                                                                                      | Wave 3                                     |
| OpenNext: own minimal construct in `shared-cdk-constructs`. No third-party construct.                                                                                                                                                                                                                                                                                      | Wave 3                                     |
| CDK versions (3-day release age): `aws-cdk-lib` 2.273.0, `aws-cdk` 2.1145.0, `constructs` 10.8.1, `cdk-nag` 3.0.2, `@opennextjs/aws` 4.1.11. License check and audit passed.                                                                                                                                                                                               | Wave 3                                     |
| 2026-11-04: remove the gate system, the Claude hooks, and Python and Go support. The gate strategy will be rethought later. | PR #43, owner 2026-11-04 |

### 3.4 Facts that differ from the first plan

- Rush tags use a slash: `project/<name>`, `kind/<kind>`. Rush does not allow a colon.
- The Result failure helper is `fail`, `Fail`, `isFail`. The lint rules reject the name `err`.
- The local compose file is `docker-compose.yml`.
- Browser tracing is a small traced `fetch` in `shared-telemetry/browser`.
- Web security headers and CSP are set in `src/proxy.ts` for each request.
- History: the hooks were in `.claude/settings.pending.json` and never became active. The file and the hooks are removed in PR #43.

## 4. Open follow-ups

Fix these as the work continues. Old tracker ids are in brackets. An open item links to its GitHub issue.

1. [`w2-fu-reset`] Dropped (removed in PR #43). Gate integrity is gone.
2. [`w2-fu-state-copy`] Dropped (removed in PR #43). `last-verify.json` and the hooks are gone.
3. [`w2-fu-noassert`] Dropped (removed in PR #43). Anti-skip is gone.
4. [`w2-fu-redact`, #17](https://github.com/vpr1995/prudhvi-software-factory/issues/17) Closed as not planned (removed in PR #43 cleanup). The Go API is gone. TS redaction stops at depth 3, and secrets in URL query strings are logged. Nobody fixed those two points. TODO(owner): open a new issue if you still want them.
5. [`w2-fu-deferred`, #18](https://github.com/vpr1995/prudhvi-software-factory/issues/18) Nonce-based CSP (web uses `'unsafe-inline'`), Docker image digest pins, BOM and NEL title handling, sha256 object-format repos.
6. [`w2-fu-docs`] Done in `8dfece4`.
7. [`fu-diffcov`, #19](https://github.com/vpr1995/prudhvi-software-factory/issues/19) Dropped: closed as not planned (removed in PR #43 cleanup). It was the 90 percent diff-coverage check.
8. `rush change --verify` cannot run until the repo has a real `origin` remote.
9. Dropped (removed in PR #43). guard-bash and the "Known limits" in `gates.md` are gone.
10. [`bl-dns`, #22](https://github.com/vpr1995/prudhvi-software-factory/issues/22) Backlog (owner, 2026-10-22): the domain is in Cloudflare. Decide later to import or create a Route53 zone, then add the ACM wildcard certificate. Until then, platform writes no `dns` or `acm` parameters, and projects use the default API and CloudFront URLs.
11. [`bl-cognito-triggers`, #23](https://github.com/vpr1995/prudhvi-software-factory/issues/23) Backlog: Cognito trigger Lambdas create each new user in the users table.
12. [`bl-users-table`, #24](https://github.com/vpr1995/prudhvi-software-factory/issues/24) Backlog: one shared DynamoDB users table (single-table design) in `platform/infra`. Projects read it. They do not keep their own user tables.
13. [`bl-dynamodb-standard`, #25](https://github.com/vpr1995/prudhvi-software-factory/issues/25) Backlog standard (owner, 2026-10-22), for the end of the build: DynamoDB is the default database because of its price. Each DB item has a Zod schema. Mapper functions convert the input (contracts) to the DB item and back, and the types match on both sides. The key attributes (partition key, sort key, index keys) and their formats are defined once in the schema, so no code writes a free-form key. Write it as a standard in `docs/standards/` with an enforcer (types plus tests, or a lint rule).
14. [`bl-envs`] Done (2026-10-23, 9e2db15 and 8ac6749): owner chose `local` + `prod` only, no plug and play, one AWS account, one user pool (platform deploys only `prod`), one client for each env, nothing deployed. Original note: Owner (2026-10-22), after Wave 3: bring a short plan first, no edits before the owner agrees. Goal: fewer environments for a personal project, for example `local` (the app runs on the Mac, `localhost:3000`, and can use cloud resources such as Cognito and DynamoDB tables) and `prod` (deployed). Environments must be plug and play: adding an environment is one config file and no code change. Today the code has `dev`, `staging` and `prod`.
15. `dependency-cruiser` is not installed and no command runs it. `ci.yml` does not run it either. Wire it in and add it to CI.
16. `test-location` ran in CI through `check-gates` in `ci.yml` (PR #8). Dropped: `check-gates` and `test-location` are removed in PR #43.
17. [`p-national-parks`] Site done (2026-10-23, 19 commits 0e17ae9..b27de44). `projects/national-parks-tracker` is a static Next.js export. It has a Leaflet and OpenStreetMap map of all 64 parks (Chiricahua, AZ, is a park from 2026-10-20), a park list with search, filter and sort, and one page for each park. The park data and the Wikimedia photo credits are in `web/data/parks.json` and `web/data/photos.json`. The owner edits `web/data/visits.json`, which ships empty. Zod contracts validate it at build time. A data test fails when an owner photo has EXIF or XMP data. No feature flag: the owner decided this exception, because the project is new and not deployed. Open items:
    - The hosting PR (S3 and CloudFront in `bin/` and `lib/`). Now issues [#35](https://github.com/vpr1995/prudhvi-software-factory/issues/35) to [#40](https://github.com/vpr1995/prudhvi-software-factory/issues/40) and [#42](https://github.com/vpr1995/prudhvi-software-factory/issues/42), open. It sets the CSP and the Referrer-Policy from the project README.
    - A faint tile seam on high-density phones (a Leaflet issue). Issue [#41](https://github.com/vpr1995/prudhvi-software-factory/issues/41), open.
    - `bl-new-project-unlock`: dropped (see item 28).
18. [`bl-opengrep-py-go`, #26](https://github.com/vpr1995/prudhvi-software-factory/issues/26) Dropped: closed as not planned (removed in PR #43 cleanup). Python and Go are gone, so the Python and Go Opengrep rules and `opengrep-changed.sh` changes are not needed. One point is not confirmed: the false match of `monorepo.no-logging-secret-fields` on `tokenCount` in `packages/logger/test/logger.test.ts:228`. TODO(owner): check if the rule in `tooling/opengrep/monorepo.yaml` still matches `tokenCount`. Nothing runs Opengrep in CI or in a git hook now.
19. [`bl-nightly-audit`, #27](https://github.com/vpr1995/prudhvi-software-factory/issues/27) Partly done (2026-10-23, 5098052): a lockfile change ran its audit in `rush gates` and at pre-push (history: `dep-checks.mjs` and `rush gates` are removed in PR #43). Now: `pre-push` and `ci.yml` run `rush audit` when `pnpm-lock.yaml` changed. Open: the nightly audit of all lockfiles. Only the pnpm lockfile exists now (no `uv.lock`, no `go.sum`). No workflow runs it yet (`nightly.yml` and `deps.yml` are not built).
20. [`bl-gate-test-load`] Dropped (removed in PR #43). The gate tests are gone.
21. [`bl-spawn-timeouts`] Dropped (removed in PR #43). The gate scripts are gone.
22. [`bl-md-lint-staged`] Owner (2026-10-23): Markdown is not in `.lintstagedrc.cjs`. A Markdown edit passes pre-commit and fails the prettier step at push. Kept as is by owner decision. TODO(owner): `pre-push` now runs only `rush audit` (PR #43). Check if a Markdown edit still fails a Prettier step somewhere.
23. [`bl-gates-base-guard`] Dropped (removed in PR #43). `GATES_BASE`, `gates-base` and the gates-relax-2 handoff are gone.
24. [`bl-gate-fixtures`, #28](https://github.com/vpr1995/prudhvi-software-factory/issues/28) Dropped: closed as not planned (removed in PR #43 cleanup). The gate fixtures script and `gate-fixtures.md` are gone.
25. [`bl-authorizer-client-check`] Closed (2026-10-23), no work needed. The authorizer already sets its JWT audience to the app client of its own stack (`packages/cdk-constructs/src/http-api.ts:266`, asserted in `projects/sample/test/infra/sample-api-stack.test.ts:202`). The `prod` API rejects tokens from the `local` client.
26. [`bl-stop-synth-env`] Done (2026-10-23, d15a4c4, docs 98bfa15). History: the Stop gate and `synth-changed` are removed in PR #43. Was: The Stop gate runs `cdk synth --quiet` with no `-c env` (`scripts/gates/lib/stop-checks.mjs`, `cdkSynthCheck`). An app that reads the `env` context always fails there. The pre-push synth (`synth-changed`) passes each env. Fix: loop over `discoverEnvironments` from `lib/synth-changed.mjs` and add a test for an app that reads `env`. Gate file, so a human applies it.
27. [`bl-cdk-test-load`] Done (2026-10-23). History: the Stop gate and `traced-python-function.test.ts` are removed in PR #43. `createVitestConfig` has a `testTimeout` option; `shared-cdk-constructs` uses 30000 ms. Was: Under the full Stop-gate verify, 7 `shared-cdk-constructs` tests time out at 5000 ms (for example `http-api.test.ts:116`, `traced-python-function.test.ts:42`). They pass alone (`rush test -o @vprprudhvi/shared-cdk-constructs`, 11 s). Same class as `bl-gate-test-load`. A fix sets `testTimeout` for CDK tests in a gate file, so a human decides.
28. [`bl-new-project-unlock`, #29](https://github.com/vpr1995/prudhvi-software-factory/issues/29) Dropped: closed as not planned (removed in PR #43 cleanup). There is no gate-file block, so a new project needs no exemption and no handoff folder. `register-project.mjs` is removed in PR #43.
29. [`bl-stop-clip-tail`, #16](https://github.com/vpr1995/prudhvi-software-factory/issues/16) Dropped (removed in PR #43). The Stop hook is gone. Closed in the backlog reset.
30. [`bl-skills-rush-add`] Dropped (removed in PR #43). PR #43 rewrote the skills, and `gates.md` and the handoff folder are gone. The dependency rule is now: run `rush add -p`; `pre-push` and CI run `rush audit` when the lockfile changes (root `CLAUDE.md`). TODO(owner): check that no skill line still says "without human approval" for a dependency.
31. [`bl-pyg-deps-push`] Dropped (removed in PR #43). Python and Go are gone.
32. [`bl-lock-install-check`] Partly done (CI, PR #8): `ci.yml` runs `rush install` on every pull request, so a lock that does not match `repo-state.json` or `package.json` fails CI. The local check is dropped: `dep-checks.mjs`, `local-gates.sh` and the `deps.yml` plan are removed in PR #43 or not built.
33. [`bl-rushjson-shape`] Dropped (removed in PR #43). The push exemption, `register-project.mjs` and the gates-relax-2 handoff are gone.
34. [`bl-gates-relax`] History (2026-10-23, 5098052): `register-project.mjs`, the audit on a lockfile change, failure logs in `.claude/state/failure-logs/`, and the pr-size limits. All of it except the audit on a lockfile change is removed in PR #43. The audit now runs from `pre-push` and `ci.yml`.
35. [`ci-local-gates-from`] History (`local-gates.sh` is removed in PR #43). `local-gates.sh` runs `rush verify --impacted-by`. On a fresh clone the dependencies have no `dist/`, so the build fails (CI run 1, TS2307). Done (2026-10-26, PR #12): `local-gates.sh` builds with `--from` first, as `ci.yml` does, and warms uv and Go before Rush (the CI run 2 failure). Follow-up (owner, 2026-10-26): `local-gates.sh` runs Bruno coverage only on the impacted API projects, as `ci.yml` does (handoff `local-gates-bruno-impacted`). PR #13 installed gitleaks and opengrep in `ci.yml`, because the gate tests needed them (the gate tests are removed in PR #43).
36. [`ci-go-cache-partial`] Dropped (removed in PR #43). Go is gone and `ci.yml` has no Go cache.
37. [`ci-flaky-axe`] `projects/sample/web/e2e/home.spec.ts:27` failed once in CI (run 40264530454, attempt 1): axe found no `<title>` after a note is saved. The rerun passed. Find the root cause. Since PR #43, CI does not run e2e, so the flake can show only in a manual `rush e2e` run.
38. [`ci-synth-arm64`] Dropped (removed in PR #43). CI does not run `cdk synth` now, and the Python bundle is gone.
39. [`ci-required-check`] Done (2026-10-25): the `main` ruleset requires a pull request and the `ci` check, and has no bypass. The owner applied it. The `risk:low`, `risk:medium`, `risk:high`, `lint-exception`, `test-removal` and `large-pr` labels exist (2026-10-26). The last three belonged to `check-gates` (removed in PR #43). TODO(owner): delete them if you do not use them.

## 5. How to start Wave 3

Start only when the owner says so.

1. Read this file, [[Plan]] sections 1 to 13, and the root `CLAUDE.md`.
2. Run `git status` and `git log --oneline -5`. The tree must be clean.
3. Run `node common/scripts/install-run-rush.js install`, then `node common/scripts/install-run-rush.js verify`. It must pass.
4. Move the issue of each Wave 3 task to In progress on the [board](https://github.com/users/vpr1995/projects/2) as the work starts.

Wave 3 scope:

| Task id               | Work                                                                                                                                                                                                                                                                                             | Owner of files                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| `w3-platform-cognito` | `platform/infra`: one Cognito user pool with Google sign-in (client id and secret in Secrets Manager `/platform/<env>/cognito/google-oauth`, created by the owner), a Cognito prefix domain, and the SSM parameters under `/platform/<env>/cognito/...`. Route53 and ACM are backlog (`bl-dns`). | `platform/**`                                                                                 |
| `w3-project-infra`    | `packages/cdk-constructs` (Lambda construct with the ADOT layer, tracing on, SSM read helpers) and `projects/sample/bin` + `lib` (API Gateway HTTP API, Lambda, OpenNext for web, own Cognito app client, DNS records). cdk-nag, assertion tests, snapshots.                                     | `packages/cdk-constructs/**`, `projects/*/bin/**`, `projects/*/lib/**`, `projects/*/cdk.json` |
| `w3-ci`               | `.github/workflows`: `ci`, `sast`, `deps`, `infra`, `claude-review`, `risk-classify`, `nightly`, `release`, `rollback`, `scorecard`. Actions pinned by SHA. Least-privilege permissions. OIDC for AWS. Status (PR #43): only `ci.yml` exists, rewritten for pull requests. The other workflows are not built. | `.github/**`                                                                                  |
| `w3-gates-scripts`    | Dropped (removed in PR #43). It was `scripts/check-gates` and `scripts/classify-risk`. | `scripts/gates/**` (removed) |
| `w3-gh-setup`         | `scripts/gh-setup.sh`: ruleset, merge queue, environments. The owner runs it.                                                                                                                                                                                                                    | `scripts/gh-setup.sh`                                                                         |

Wave 3 rules:

- Never run `cdk deploy` or `cdk destroy`. Use `cdk synth` and a read-only `cdk diff` only.
- Split the agents by the file owners in the table above. They can run in parallel.
- Each builder runs `verify --only` for its own packages. The orchestrator runs one full verify at integration.
- Use a bounded review: one review per area, then skeptics with fixed pass criteria.

Wave 4 (after Wave 3): dropped. It was the gate fixtures script (plan section 11) and the activation of `.claude/settings.pending.json`. Both are removed in PR #43. Gate strategy: to be rethought (owner, 2026-11-04).
