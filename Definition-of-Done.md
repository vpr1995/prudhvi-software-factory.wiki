# Definition of Done

Each issue links to this page. A ticket is done when every item below is true. Each item links to its source rule in the repo.

## Proof

- [ ] You ran `node common/scripts/install-run-rush.js verify`. You pasted the real output in the PR. Do not write "done" without output. CI runs build, lint, typecheck, test, and e2e for each impacted project. CI does not run `cdk synth`. The `verify` skill runs it for infra changes. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 1, [PR template](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/pull_request_template.md))
- [ ] The PR body has these sections, all filled: Summary, Linked issue, Testing, Risk tier with a reason, How to revert, Feature flag. ([git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) section 6)
- [ ] The PR links the issue with `Closes #n`. ([PR template](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/pull_request_template.md))

## Scope

- [ ] The change does one thing. The diff is small. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 5, [git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) section 5)
- [ ] You worked only in this repository or its git worktrees. You did not build in a copy outside git. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 13)

## Tests and checks

- [ ] The issue came from the Ticket issue form (`.github/ISSUE_TEMPLATE/ticket.yml`). See [[Ticket Workflow]].
- [ ] Each bug fix has a test that fails before the fix. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 5)
- [ ] You did not skip, delete, or weaken a test, a lint rule, or a threshold. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 2, [testing](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/testing.md) section 4)
- [ ] Coverage meets the thresholds: lines 80%, branches 75%. CI checks that tests run at least 80% of the changed lines. ([testing](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/testing.md) section 2)
- [ ] Each new API route has a Bruno request with docs and assertions. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 10, [testing](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/testing.md) section 8)
- [ ] Each new web page has a Playwright spec with `page.goto` and an axe check. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 10, [testing](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/testing.md) section 9)
- [ ] You did not use `--no-verify`, `git push --force`, `cdk deploy`, or `cdk destroy`. You did not deploy. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 4, [git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) section 4)

## Code rules

- [ ] Each new user-visible behavior sits behind a flag from `packages/flags`. If there is none, the flag field says `none` and why. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 6, [PR template](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/pull_request_template.md))
- [ ] Contracts (Zod) hold the API shape. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 7)
- [ ] Config is read only in `config.ts`. Input is validated with the project contracts. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 8)
- [ ] Logs use `@vprprudhvi/shared-logger` and carry trace ids. No log line has secrets or personal data. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 9)
- [ ] The diff has no secrets, no `.env` file, and no personal data. ([PR template](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/pull_request_template.md))
- [ ] You added dependencies only with `rush add -p <pkg>`. You did not run `npm install`, `pnpm install`, or `pnpm add`. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 3)

## Commits and review

- [ ] Branch name is `<type>/<short-kebab>`. Commit messages follow Conventional Commits and keep the `Co-Authored-By` footer. ([git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) sections 1 and 2)
- [ ] You set one `risk:low`, `risk:medium`, or `risk:high` label, with a reason. Use the highest tier that matches a changed path. ([risk-tiers](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/risk-tiers.md) sections 2 and 5)
- [ ] `platform/**`, `packages/**`, `tooling/**`, and `.github/**` changes get the owner's review. `projects/*/bin/**` and `projects/*/lib/**` changes pass the infra reviewer (a read-only agent that runs locally) and cdk-nag (it runs in the infra unit tests). ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 11, [risk-tiers](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/risk-tiers.md))
- [ ] The owner reviewed the PR and merged it. GitHub does not enforce an approval count. The `main` ruleset requires the checks `ci-result` and `gitleaks`, with the branch up to date. ([risk-tiers](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/risk-tiers.md))
- [ ] You needed no more than 3 review rounds. After 3 failed rounds, you stopped and asked the human. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 12)
- [ ] The PR merged. The ruleset allows merge, squash, and rebase. ([git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) section 7)
