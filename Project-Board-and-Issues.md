# Project board and issues

All work is tracked in the organization's **Blood Connect** project (GitHub → `blood-connect-team` → Projects).

## Issue types
| Type | For |
|---|---|
| **Bug** | something is broken |
| **Feature** | new or changed behaviour |
| **Security** | security or privacy problems (sensitive details go through private vulnerability reporting, not a public issue) |

Use the issue templates (Task, Bug, Feature) when creating one.

## Fields
| Field | Values |
|---|---|
| Status | Backlog → Ready → In Progress → In Review → Changes Requested / Blocked → Done |
| Priority | P0 (urgent) … P3 (nice to have) |
| Size | XS, S, M, L, XL |
| Workstream | A–D |
| Phase | 0–3 |
| Blocked by | issue numbers this depends on |

Milestones group issues into roadmap steps (e.g. `M0.4 Real identity`).

## Status rules
- **Ready**: clear acceptance criteria, no blockers, sized. Only Ready issues are picked up.
- **In Progress**: someone is assigned and has a branch. Keep your own work in progress small (one or two issues).
- **In Review**: PR is open and ready.
- **Changes Requested**: reviewer asked for changes.
- **Blocked**: waiting on something; write what in a comment and fill *Blocked by*.
- **Done**: PR merged (moves automatically when the PR closes the issue).

## Claiming and releasing
- Claim: comment, assign yourself, move to **In Progress**.
- Release: unassign, comment what is done and left, move back to **Ready**.

## Writing a good issue
- One problem or one feature.
- **Acceptance criteria** as a checklist: they are the definition of done for you and your AI tool.
- No secrets, no personal data, no screenshots of real users.
