# Definition of Done

Each issue links to this page. A ticket is done when every item below is true. Each item links to its source rule in the repo.

## Proof

- [ ] You ran `node common/scripts/install-run-rush.js verify`. You pasted the real output in the PR. Do not write "done" without output. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 1, [PR template](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/pull_request_template.md))
- [ ] The PR body has these sections, all filled: Summary, Linked issue, Testing, Risk tier with a reason, How to revert, Feature flag. ([git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) section 6)
- [ ] The PR links the issue with `Closes #n`. ([PR template](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/pull_request_template.md))

## Scope

- [ ] The change does one thing. The diff is small. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 6, [git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) section 5)
- [ ] You did not split the change into many pushes to pass a gate. You ran the checks once, on the last commit of the push. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 15)
- [ ] You worked only in this repository. You did not build in a copy. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 14)

## Tests and gates

- [ ] Each bug fix has a test that fails before the fix. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 6)
- [ ] You did not skip, delete, or weaken a test, a lint rule, a threshold, or a gate. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 2, [testing](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/testing.md) section 4)
- [ ] Coverage meets the gates: lines 80%, branches 75%, changed lines 90%. ([testing](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/testing.md) section 2)
- [ ] Each new API route has a Bruno request with docs and assertions. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 11, [testing](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/testing.md) section 9)
- [ ] Each new web page has a Playwright spec with `page.goto` and an axe check. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 11, [testing](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/testing.md) section 10)
- [ ] No gate file changed. If one must change, a human does it. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 3, [gates](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/gates.md) sections 2 and 7)
- [ ] You did not use `--no-verify`, `git push --force`, `cdk deploy`, or `cdk destroy`. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 5, [git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) section 4)

## Code rules

- [ ] Each new user-visible behavior sits behind a flag from `packages/flags`. If there is none, the flag field says `none` and why. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 7, [PR template](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/pull_request_template.md))
- [ ] Contracts (Zod) hold the API shape. You did not edit generated Python or Go code. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 8)
- [ ] Config is read only in `config.ts`. Input is validated with the project contracts. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 9)
- [ ] Logs use `@vprprudhvi/shared-logger` and carry trace ids. No log line has secrets or personal data. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 10)
- [ ] The diff has no secrets, no `.env` file, and no personal data. ([PR template](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/pull_request_template.md))
- [ ] You added dependencies only with `rush add -p <pkg>`. You did not run `npm install`, `pnpm install`, or `pnpm add`. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 4)

## Commits and review

- [ ] Branch name is `<type>/<short-kebab>`. Commit messages follow Conventional Commits and keep the `Co-Authored-By` footer. ([git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) sections 1 and 2)
- [ ] You set one risk tier with a reason. Use the highest tier that matches a changed path. ([risk-tiers](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/risk-tiers.md) sections 2 and 5)
- [ ] `platform/**` and `packages/**` changes have a human approval. `projects/*/bin/**` and `projects/*/lib/**` changes pass the infra reviewer, cdk-nag, and the synth gate. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 12, [risk-tiers](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/risk-tiers.md))
- [ ] Approvals match the tier. A bot approval does not count. A human approves the latest commit. All review threads are resolved. ([risk-tiers](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/risk-tiers.md) section 3)
- [ ] You needed no more than 3 review rounds. After 3 failed rounds, you stopped and asked the human. ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 13)
- [ ] The PR merged by squash or rebase. ([git-workflow](https://github.com/vpr1995/prudhvi-software-factory/blob/main/docs/standards/git-workflow.md) section 7)
