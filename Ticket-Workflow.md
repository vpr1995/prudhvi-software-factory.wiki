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

## Rules

1. The owner grooms the board. The owner writes and orders the tickets.
2. Each issue has three parts: **Context**, **Acceptance**, **Notes**.
3. Only a human edits Acceptance. An agent never changes it. An agent can ask for a change in a comment.
4. A ticket is Ready only when it has the `agent:ready` label and an Acceptance list.
5. Each issue links to [[Definition of Done]]. The Definition of Done applies to every ticket.
6. One ticket is one PR. The PR body has `Closes #n`.
7. The issue closes when the PR merges. The agent never closes an issue.
8. Work one ticket at a time. Rush runs one command at a time.
9. Set `needs-human` and write a comment when any of these is true:
   - The work needs a gate-file change ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 3).
   - The work needs a decision that the ticket does not make.
   - The PR had 3 failed review rounds ([CLAUDE.md](https://github.com/vpr1995/prudhvi-software-factory/blob/main/CLAUDE.md) rule 13).
10. A blocked ticket gets the `blocked` label and a comment that names the blocker.

## Agent loop (planned, not active)

The loop does not exist yet. It starts only after the owner says so. Until then, the owner starts each ticket by hand.

The planned loop:

1. List the open issues with the label `agent:ready`. Skip any issue with `needs-human` or `blocked`.
2. Take the first issue on the board. Add `agent:in-progress`. Move it to In progress.
3. Read the issue, [[Definition of Done]], and the repo `CLAUDE.md`.
4. Create a branch. Do the work. Run `verify`.
5. Open one PR with `Closes #n`. Move the ticket to In review.
6. Fix review findings. After 3 failed rounds, add `needs-human`, write a comment, and stop.
7. After the merge, GitHub closes the issue. Remove `agent:in-progress`. Take the next ticket.
