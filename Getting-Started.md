# Getting started

## 1. Install once
| Tool | Version | Why |
|---|---|---|
| Git | any recent | version control |
| Node.js | **24** (see `.nvmrc`; `nvm use` picks it) | runs the app and tools |
| npm | comes with Node | packages (always `npm ci`; the lockfile is committed) |
| GitHub CLI `gh` | optional | PRs from the terminal |
| Docker Desktop | optional, only for the **local database** | runs Supabase on your machine |

You also need to be in the GitHub organization **`blood-connect-team`** (ask a release owner).

## 2. Clone and run (frontend only, no Docker)
```bash
git clone https://github.com/blood-connect-team/BloodConnect.git
cd BloodConnect
nvm use
npm ci
cp .env.example .env.local
npm run dev
```
Open http://localhost:5173. Without a database, data screens show errors; that is expected. To see the full app, use your PR's **preview link** (see [[Testing and Previews]]) or set up the local database below.

## 3. Full local setup (with Docker)
```bash
npx supabase start
```
It prints an **API URL** and a **publishable key**. Put them in `.env.local`:
```
VITE_SUPABASE_URL="http://127.0.0.1:55321"
VITE_SUPABASE_ANON_KEY="<the publishable key it printed>"
VITE_ENABLE_DEV_LOGIN="true"
```
Then:
```bash
npx supabase db reset
npm run dev
```
- Log in with **any** email. The login email lands in **Mailpit** at http://127.0.0.1:55324 (nothing is really sent).
- Local data is yours alone; `db reset` wipes it and rebuilds the database from `supabase/migrations`.
- Ports are `553xx` (not Supabase's default `543xx`) because Windows often reserves those.
- Docker needs memory. If `supabase start` fails with "cannot allocate memory", close heavy apps and try again.

## 4. Before every commit
```bash
npm run check
```
(lint + tests + build)

## 5. Read next
[[Development Workflow]] → [[Using AI Coding Tools]] → [[Coding Standards]]
