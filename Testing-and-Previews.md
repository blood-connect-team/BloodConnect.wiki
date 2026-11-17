# Testing and previews

## Before every commit
```bash
npm run check      # lint + unit tests + build (the same as CI)
```
- Unit tests: `src/**/*.test.js` with Node's built-in test runner (`node:test`). Put tests next to the code (example: `src/utils/phone.test.js`). Pure logic in `utils/` and `services/` should have tests.
- Database tests: `supabase/tests/database/*.test.sql` (pgTAP), run with `npx supabase test db` (needs Docker).

## Your preview link
Every PR into `main` gets its own live copy after CI passes:
```
https://<your-branch-name>.blood-connect-65z.pages.dev
```
(slashes become dashes, e.g. `feat/26-donor-flow` → `feat-26-donor-flow`). Find it on the PR as **View deployment** / the `deploy-preview` check. It updates on every push.

Previews use the **staging** database (synthetic data only).

## Logging in on a preview
Use the **Dev / test account** box at the bottom of the login page (it exists only on previews and locally, never on production). The account details are shared **privately** by the release owners; never post them in GitHub.

- **Do not use email login on previews.** Staging uses Supabase's free built-in email, which sends only a few emails per hour for the whole team.
- The dev account is **shared**: other devs see the same profile and requests. Only enter fake data (fake names, `0300 0000000`).
- To test email login, do it **locally** (emails go to Mailpit, no limit). See [[Getting Started]].

## Manual check list for UI changes
- [ ] Desktop and 375 px width
- [ ] Loading, error, empty and data states
- [ ] Keyboard: tab through the form, labels read correctly
- [ ] No console errors
- [ ] Screenshots in the PR (synthetic data)

## Rule of thumb
Do not say "it works" unless you ran it. In the PR, write what you tested and what you did not.
