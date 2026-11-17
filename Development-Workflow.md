# Development workflow

```
Issue (Ready) → claim → branch → code (with your AI tool) → npm run check → PR into main
   → CI green → preview link (check it yourself) → review → merge → production
```

## 1. Pick a task
- Board view **Ready to claim** (see [[Project Board and Issues]]). Comment that you are taking it, assign yourself, move it to **In Progress**.
- One person per issue. One issue per branch and PR.

## 2. Branch
```bash
git switch main && git pull
git switch -c <type>/<issue-number>-<short-slug>
```
Types: `feat`, `fix`, `sec`, `refactor`, `test`, `docs`, `chore`. Example: `feat/26-donor-response-flow`.

## 3. Code
- Follow [[Coding Standards]] and, with an AI tool, [[Using AI Coding Tools]].
- Commit message format: `type(scope): summary (#issue)`, e.g. `fix(dashboard): show error when loading fails (#5)`.
- **You are the author.** No AI co-author lines or "Generated with …" footers.
- Run `npm run check` before pushing.

## 4. Pull request
1. Push and open a PR **into `main`** (a draft is fine early).
2. First line: `Closes #<issue>`. Fill every section of the template, including **AI usage**, screenshots (desktop + 375 px wide, synthetic data) and the checklists.
3. Keep it small: under ~400 changed lines (lockfile excluded).

## 5. What runs automatically
| Check | When | Result |
|---|---|---|
| `ci` | every push | install → lint → tests → build. Must pass. |
| `gitleaks` | every push | blocks committed secrets. Must pass. |
| `db` | when `supabase/` changes | real Postgres: migrations + database tests |
| `deploy-preview` | after `ci` passes | your own link `https://<branch>.blood-connect-65z.pages.dev` |

Check your work on the preview yourself; nobody needs to approve that.

## 6. Review and release
- A **release owner** (Arham or Ammar) reviews. Fix requested changes with new commits on the same branch.
- Turn on **auto-merge (squash)**: once approved and green, the PR merges itself and **production deploys automatically**.
- Release owners may merge their own PRs; CI is still required for everyone.

## 7. Can't finish?
Unassign yourself, comment what is done and what is left, and move the issue back to **Ready**.
