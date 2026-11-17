# Using AI coding tools

Most of us build with an AI tool. That is fine, as long as **every tool follows the same rules**, so the code stays consistent and we do not pile up tech debt.

## One standard: `AGENTS.md`
All rules for AI tools are in [`AGENTS.md`](https://github.com/blood-connect-team/BloodConnect/blob/main/AGENTS.md) at the repo root. Each tool is pointed to it automatically:

| Tool | File it reads | What that file does |
|---|---|---|
| Codex, Cursor | `AGENTS.md` | the rules themselves |
| Claude Code | `CLAUDE.md` | imports `AGENTS.md` |
| Gemini / Antigravity | `GEMINI.md`, `.agent/rules/blood-connect.md` | point to `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` | points to `AGENTS.md` |

**Never add project rules to those pointer files.** Change `AGENTS.md` in a PR, so every tool gets the change.

## What the rules make the AI do (summary)
1. Read the issue and the existing code **before** writing.
2. Stay inside **one issue**; list other problems instead of fixing them on the side.
3. **Reuse** existing helpers (services, `useAuth`, `normalizePhone`, `listCities`, `cn`, toast, lucide icons) instead of inventing new ones.
4. Handle loading / error / empty / data states; label every form field; no fake data.
5. Change the database **only** through a new migration plus tests.
6. Never put secrets or real personal data anywhere.
7. Run `npm run check`; never disable lint rules or CI to get green.
8. Stop and ask a human about new dependencies, auth or production settings, CI files and big design choices.

## Good habits when prompting
- Start with: *"Read AGENTS.md and issue #NN, then propose a plan before changing code."*
- Give it the issue's **acceptance criteria** and ask it to tick them off at the end.
- Ask for **small steps** and review each diff. You must understand every line you commit.
- Ask it to run `npm run check` and to tell you what it did **not** verify.
- If it wants to add a package or a new helper, ask: *"Does something in the repo already do this?"*

## Never paste into an AI tool
- Passwords, keys, tokens, the dev account details, connection strings.
- Real names, phone numbers or emails of donors or patients (use `0300 0000000`, `name@example.test`).
- Anything from a production database.

## In your PR
Fill the **AI usage** section: which tool you used, and confirm you reviewed every line and pasted no secrets or personal data.
