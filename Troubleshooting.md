# Troubleshooting

## App / login
| Symptom | Cause | Fix |
|---|---|---|
| "Network problem" on every action | the build has no Supabase settings (falls back to localhost) | locally: fill `.env.local` and restart `npm run dev`; on previews: tell a release owner |
| "Invalid API key" | wrong value in `VITE_SUPABASE_ANON_KEY` | use the **publishable** key; restart dev server |
| Login email never arrives (preview) | free email limit reached | use the dev / test account on previews |
| Login link opens the wrong site | link opened in another browser/device, or URL not allowed | open the link in the same browser; release owners manage allowed redirect URLs |
| Stuck on "Complete your profile" | profile not saved | check the error toast (phone must be a valid Pakistani mobile or start with `+`) |
| "Invalid login credentials" on dev login | wrong dev account details | ask a release owner (never post them in GitHub) |

## Local database (Docker)
| Symptom | Fix |
|---|---|
| `supabase start`: port not allowed / forbidden (Windows) | the repo already uses ports `553xx`; make sure you pulled the latest `supabase/config.toml` |
| `cannot allocate memory` / `uv_spawn` error | close heavy apps (or stop `npm run dev`), then retry |
| Changes to `supabase/config.toml` not applied | `npx supabase stop`, then `npx supabase start` |
| Database looks wrong / old | `npx supabase db reset` (wipes local data) |

## CI
| Symptom | Fix |
|---|---|
| `npm ci` says the lockfile is out of sync | use Node 24 (`nvm use`), run `npm install`, commit `package-lock.json` |
| Lint fails | `npm run lint` locally and fix the code (do not disable rules) |
| Build fails only on CI | file name **case** differs (Linux is case-sensitive) |
| `gitleaks` fails | you committed something secret-like: tell a release owner; the secret must be rotated |
| No preview link | the PR must target `main` and `ci` must pass |

More: [`docs/DEVOPS.md` → Common CI failures](https://github.com/blood-connect-team/BloodConnect/blob/main/docs/DEVOPS.md).

Still stuck? Ask in the team group or comment on your issue with what you tried (no secrets, no personal data).
