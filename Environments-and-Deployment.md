# Environments and deployment

| Environment | URL | Built from | Database | Data |
|---|---|---|---|---|
| **Local** | http://localhost:5173 | your working copy | local Supabase (Docker) | yours, synthetic |
| **Preview** | `https://<branch>.blood-connect-65z.pages.dev` | each PR into `main` | Supabase **staging** | synthetic, shared by the team |
| **Production** | https://blood-connect-65z.pages.dev | `main` after merge | Supabase **staging** for now | synthetic for now |

> Production will get its **own** Supabase project before real users are invited. Until then, treat everything as test data.

## How code goes live
1. PR into `main` → `ci` passes → preview deploys (`deploy-preview`).
2. A release owner approves (or merges their own PR) → squash merge into `main`.
3. `main` builds again → `deploy-production` publishes it. Database migrations go to staging via `migrate-staging`.

Only release owners can get code into production. Nobody pushes to `main` directly.

## Configuration
Frontend settings are **public** values set per GitHub environment (*Settings → Environments → preview / production → Variables*):
| Name | Meaning |
|---|---|
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | the **publishable** key (safe in the browser; RLS protects the data) |
| `VITE_ENABLE_DEV_LOGIN` | `true` **only** on preview: shows the dev account box |

Real secrets (Cloudflare token, database connection string) are GitHub **secrets**, managed only by release owners. Never ask for them, never print them.

## Accounts (all free plans)
| Service | Used for | Admins |
|---|---|---|
| GitHub org `blood-connect-team` | code, CI, board, wiki | release owners |
| Cloudflare Pages | hosting previews + production | release owners |
| Supabase org `blood-connect-team` | database + auth | release owners |

Free-plan notes: an inactive Supabase project gets paused (a release owner restores it); built-in auth email is rate-limited.

## Releases
At the end of a milestone a release owner tags a version (`v0.1.0`, …) on `main` and publishes generated release notes. Details: [`docs/DEVOPS.md`](https://github.com/blood-connect-team/BloodConnect/blob/main/docs/DEVOPS.md).
