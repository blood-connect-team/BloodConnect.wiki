# Architecture

## Stack
React 19 · React Router 7 · Vite 8 · Tailwind CSS 4 · Supabase (Postgres + Auth + Row Level Security) · Cloudflare Pages (hosting) · GitHub Actions (CI/CD). Decision record: [ADR 0001](https://github.com/blood-connect-team/BloodConnect/blob/main/docs/adr/0001-backend-platform.md).

## Folders
```
src/
  app/            AuthProvider (session, profile, donor), router + ProtectedRoute, layouts
  pages/<Name>/   one folder per route (index.jsx)
  components/     shared UI (common/, navigation/, forms/)
  services/       all Supabase calls: auth.js, profile.js, requests.js, errors.js
  lib/supabase.js the single Supabase client (public URL + publishable key only)
  utils/          pure helpers + *.test.js
supabase/
  migrations/     schema, grants, RLS policies, database functions
  tests/database/ pgTAP tests
  templates/      login email template (local)
  config.toml     local stack settings
.github/workflows ci.yml (lint/test/build + deploys), secrets.yml (gitleaks), db.yml (database)
```

## Routes
| Path | Who | What |
|---|---|---|
| `/` | everyone | landing |
| `/login` | everyone | email login (link or code); dev account box on previews |
| `/register` | logged in | complete profile (name, phone) + optional donor details |
| `/dashboard` | logged in + profile | matching requests, accept/withdraw, my requests |
| `/request` | logged in + profile | create a blood request |
| `/admin` | logged in (admin check: issue #19) | admin |

`ProtectedRoute`: no session → `/login?next=…`; session but no profile → `/register?next=…`.

## Login
1. User enters an email → Supabase sends a login email.
2. User opens the link (or types the code where the email shows one) → session.
3. `AuthProvider` loads `profiles` and `donors` for that user.
4. No profile yet → `/register`.

No passwords for real users. Previews also have a shared **dev / test account** (details shared privately).

## Data model (simplified)
| Table | Holds |
|---|---|
| `cities` | reference list (16 Pakistani cities), public read |
| `profiles` | one per user: full name, phone (E.164), role (`user` / `admin`) |
| `donors` | donor details for a profile: blood group, city, area, availability |
| `blood_requests` | requester, blood group, units, city, hospital, urgency, contact phone, status, expiry (48 h) |
| `request_responses` | a donor's answer to a request: accepted / withdrawn / donated |
| `notifications`, `reports` | prepared for later features |

## Privacy by design (database functions)
The browser never reads other people's rows directly. Instead:
| Function | Returns |
|---|---|
| `get_active_requests_for_me()` | open requests matching **my** blood group and city (no requester identity) |
| `get_request_contacts(request_id)` | owner: names/phones of donors who accepted · accepted donor: requester's contact · anyone else: nothing |
| `count_matching_donors(request_id)` | only a **count** of available matching donors for **my** request |

Details: [[Database and Security]].
