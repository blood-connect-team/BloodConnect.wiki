# Database and security

## Golden rules
1. **The database changes only through migrations** in `supabase/migrations/`. Never through the Supabase dashboard's table or SQL editor (read-only queries are fine).
2. **Never edit a migration that is on `main`.** Add a new one.
3. **Every table has Row Level Security (RLS)** and explicit grants. Deny by default.
4. **Only the publishable key** may be in frontend code or `VITE_*` variables. Secret/service keys and database passwords never go into the repo, the browser, logs, screenshots, issues, chat or an AI tool.
5. **No real personal data** in code, tests, seeds, screenshots, PRs or AI tools. Use synthetic data.

## Changing the database
```bash
npx supabase migration new add_something   # creates supabase/migrations/<timestamp>_add_something.sql
# write the SQL: table, enable RLS, grants, policies
npx supabase db reset                      # rebuild locally from all migrations
npx supabase test db                       # run pgTAP tests
```
- New table checklist: `enable row level security`; `grant` only what the app needs; a policy per action; tests.
- Policy, grant or `security definer` changes need **pgTAP tests** and the **`security-review`** label (two approvals, one from a code owner).
- `security definer` functions: `set search_path = ''`, fully qualified names (`public.table`), `revoke … from public, anon`, then grant to `authenticated`.

## What happens after merge
The `db` workflow tests the migrations on a real Postgres in every PR. After merge to `main`, **`migrate-staging`** applies new migrations to the staging database automatically (dry run first). Check its log.

## Who can see what (current rules)
| Data | Visible to |
|---|---|
| Cities | everyone |
| My profile, my donor details, my requests | me |
| Someone's name/phone | only the other side of a request **after** the donor accepted |
| Donor lists | **nobody** (only a count of matching donors for my own request) |
| Roles | users can never change their own role (admin-only, issue #19) |

## If a secret leaks
Follow [`SECURITY.md`](https://github.com/blood-connect-team/BloodConnect/blob/main/SECURITY.md): tell a release owner immediately; the key is **rotated first** (deleting it from the code is not enough, it stays in git history).

## Reporting a vulnerability
Use GitHub's **private vulnerability reporting** (Security tab → Report a vulnerability). Never open a public issue for a security problem.
