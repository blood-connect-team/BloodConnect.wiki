# Blood Connect developer guide

Welcome! This wiki is the **guide book** for everyone who builds Blood Connect. Read it once from top to bottom, then use it as a reference.

> **Source of truth:** if this wiki and the repository ever disagree, the repository wins:
> [`AGENTS.md`](https://github.com/blood-connect-team/BloodConnect/blob/main/AGENTS.md) (rules for AI tools and devs) · [`CONTRIBUTING.md`](https://github.com/blood-connect-team/BloodConnect/blob/main/CONTRIBUTING.md) (process) · [`SECURITY.md`](https://github.com/blood-connect-team/BloodConnect/blob/main/SECURITY.md) · [`docs/DEVOPS.md`](https://github.com/blood-connect-team/BloodConnect/blob/main/docs/DEVOPS.md).
>
> **This wiki is public.** It never contains passwords, keys, the dev account details or any personal data. Those are shared privately by the release owners.

## What Blood Connect does
Connects people who urgently need blood with registered voluntary donors **in the same city** (Pakistan).
- A **requester** creates a request (hospital, blood group, city, units, urgency).
- **Donors** with the same blood group in that city, who are available, see the request.
- A donor taps **"I can donate"**. Only then do the two see each other's name and phone.
- **Nobody can browse donors.** Privacy comes before features.

## Start here
| # | Page | Read it when |
|---|---|---|
| 1 | [[Getting Started]] | Your first day: tools, clone, run the app |
| 2 | [[Development Workflow]] | Every task: issue → branch → PR → preview → release |
| 3 | [[Using AI Coding Tools]] | You use Claude Code, Codex, Antigravity, Cursor or Copilot |
| 4 | [[Coding Standards]] | Before writing code |
| 5 | [[Architecture]] | You need to know where things live and how data flows |
| 6 | [[Database and Security]] | You touch data, login or the database |
| 7 | [[Testing and Previews]] | You want to check your work |
| 8 | [[Environments and Deployment]] | You wonder where code runs and how it goes live |
| 9 | [[Project Board and Issues]] | Picking, claiming and finishing tasks |
| 10 | [[Troubleshooting]] | Something does not work |

## People
- **Release owners** (review PRs, merge to production, hold the accounts): Arham and Ammar.
- Questions: ask in the team group or on the issue. Never post secrets in issues, PRs or this wiki.
