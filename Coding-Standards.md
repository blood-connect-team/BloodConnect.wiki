# Coding standards

The full rule list is in [`AGENTS.md`](https://github.com/blood-connect-team/BloodConnect/blob/main/AGENTS.md). This page explains the most important ones with examples.

## Reuse, don't re-invent
| Need | Use | Not this |
|---|---|---|
| Talk to the database | a function in `src/services/*` built with `unwrap()` | `supabase.from(...)` inside a page |
| Current user, profile, donor | `useAuth()` | `localStorage`, fetching the profile again |
| Protect a page | wrap the route in `<ProtectedRoute>` (`src/app/router/index.jsx`) | redirect logic in the page |
| Phone numbers | `normalizePhone()`, `whatsAppLink()` (`src/utils/phone.js`); stored as `+92…` | a new regex |
| Blood groups, urgency | `BLOOD_GROUPS`, `URGENCY_LEVELS` (`src/services/requests.js`) | hard-coded lists |
| Cities | `listCities()` | hard-coded city lists |
| CSS classes | `cn()` (`src/utils/cn.js`) + Tailwind | inline style objects |
| Messages to the user | `toast` (`react-hot-toast`) | `alert()` |
| Icons | `lucide-react` | another icon package |

Search the repo before adding a helper. One library per job.

## Every data screen has 4 states
1. **Loading**: "Loading…" or a loader.
2. **Error**: a readable message (from `error.message`), never a blank screen.
3. **Empty**: say what is missing and what to do ("No open requests for O+ in Lahore right now.").
4. **Data**.

## Forms
- Every input has `<label htmlFor="...">`.
- Validate on submit; show the error under the field (`aria-invalid`, `aria-describedby`); focus the first invalid field.
- Disable the submit button while saving; show success/failure with `toast`.
- Good examples: `src/pages/Register`, `src/pages/EmergencyRequest`.

## Style
- JavaScript + JSX, function components and hooks, 2 spaces, single quotes, semicolons.
- No `setState` directly inside an effect body (lint rule); see the loading pattern in `src/pages/Dashboard`.
- Pages over ~300 lines: split into components inside the page's folder.
- No commented-out code, no unused files: delete what you replace.
- No `console.log` of personal data; remove debug logs.
- Check every UI change at **375 px** (mobile) and desktop width.

## Never
- Fake data in the UI (fake donors, fake counts, "success" without a real result).
- Hard-coded keys, URLs of other environments, or credentials.
- Disabling ESLint rules or CI checks to get green.

## Legacy code: do not copy
Left over from the hackathon, scheduled for cleanup: `pages/Notifications`, `pages/Confirmation`, `pages/Admin`, `components/navigation/Sidebar.jsx`, `components/forms/Input.jsx`, `utils/bloodGroupNormalizer.js`.
