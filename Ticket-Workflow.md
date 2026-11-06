# Ticket Workflow

This page tells how a ticket moves from idea to done. Tickets are GitHub Issues. The board is [Project 2](https://github.com/users/vpr1995/projects/2). The repo is `vpr1995/prudhvi-software-factory`.

## Statuses

A ticket moves in this order:

**Backlog → Ready → In progress → In review → Done**

| Status      | Meaning                                                  |
| ----------- | -------------------------------------------------------- |
| Backlog     | The owner has an idea. The ticket is not complete.       |
| Ready       | The ticket has `agent:ready` and an Acceptance list.     |
| In progress | One agent or person works on the ticket. A branch exists. |
| In review   | A PR is open. The review runs.                           |
| Done        | The PR merged. GitHub closed the issue.                  |

## Labels

| Label               | Meaning                                                                        |
| ------------------- | ------------------------------------------------------------------------------ |
| `agent:ready`       | An agent can take this ticket.                                                 |
| `agent:in-progress` | An agent works on this ticket now.                                             |
| `needs-human`       | The agent stopped. A human must act. The ticket has a comment that tells why.  |
| `blocked`           | Another ticket or an outside event blocks the work.                            |
| `risk:low`, `risk:medium`, `risk:high` | The risk tier of a PR. The agent sets one on each PR: the highest tier that matches a changed path. The label is for the reviewer. The CI test guard also reads it: `risk:high` turns its findings into warnings. |

## Rules

1. The owner grooms the board and orders the tickets. The owner writes each ticket, or approves the draft text of the `plan-tickets` skill before the agent creates the issues.
2. Create each issue with the Ticket issue form ([ticket.yml](https://github.com/vpr1995/prudhvi-software-factory/blob/main/.github/ISSUE_TEMPLATE/ticket.yml)). It has these fields: **Context**, **Acceptance**, **Risk tier**, **Notes**, and a Definition of Done checkbox. Blank issues are off.
3. Only a human edits Acceptance. An agent never changes it. An agent can ask for a change in a comment.
4. A ticket is Ready only when it has the `agent:ready` label and an Acceptance list.
5. Each issue links to [[Definition of Done]]. The Definition of Done applies to every ticket.
6. One ticket is one PR. The PR body has `Closes #n`.
7. The issue closes when the PR merges. The agent never closes an issue.
8. Work one ticket at a time. Rush runs one command at a time.
9. Set `needs-human` and write a comment when any of these is true:
   - The work needs a decision that the ticket does not make.
   - The PR had 3 failed review rounds ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 12).
   - CI failed 3 times on the PR (the CI cap of `/work-ticket`).
   - A sub-skill of `/work-ticket` stopped or asked the human (for example `implement-feature`, `verify`, `pre-pr`, or `pr-description`).

   At a stop, `/work-ticket` sets `needs-human`, removes `agent:in-progress`, and comments on the issue. If no PR exists, it opens a draft PR with `Closes #n` and the blocker. It posts one `factory-metrics` comment.
10. A blocked ticket gets the `blocked` label and a comment that names the blocker.

## Work on a ticket

The owner starts each ticket by hand. There is no bot account. The agent works under the owner's GitHub user. The owner reviews and merges each PR. GitHub does not enforce this.

1. Read the issue, [[Definition of Done]], and the repo `CLAUDE.md`.
2. Create a branch. Do the work. Run `rush verify` by hand and keep the output.
3. Open one PR with `Closes #n`. Set one `risk:*` label.
4. Fix review findings. After 3 failed rounds, add `needs-human`, write a comment, and stop.
5. After the merge, GitHub closes the issue.

## Designed work

An M or L feature (a new route, page, stack, package, or data shape) goes through the design stages. A bug fix, a doc change, or a dependency bump skips them and starts at a ticket. The owner starts each stage by hand. Each gate is a decision of the owner.

1. `/brainstorm`: writes `docs/designs/<slug>/brief.md`. **GATE 1:** the owner agrees the brief.
2. `/design`: writes `docs/designs/<slug>/design.md`.
3. `/design-review`: 5 read-only agents check the design. The skill opens the design PR. **GATE 2:** the owner merges the design PR.
4. `/plan-tickets`: drafts one parent issue and one sub-issue for each task. The owner approves the draft text before the skill creates the issues. **GATE 3:** the owner adds `agent:ready` to each ticket.
5. `/work-ticket <n>`: works one ticket and opens a PR. CI runs. **GATE 4:** the owner merges the PR.

The skills are in `.claude/skills/`. The design is in `docs/designs/`.
