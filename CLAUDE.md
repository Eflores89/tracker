# Tracker

A customizable daily tracker at track.enelmargen.org: items with recurrence and expiry, several
types (counter, checkbox, select-one, rating, multi-select), streaks and a heatmap. A static app
(`index.html`, `app.js`, `style.css`) with Supabase (Postgres) as the database, called straight
from the browser. `README.md` covers features and the Supabase setup.

How work is done here (issue → branch → merge into `main`, docs in every commit) is in
`.claude/rules/solo-workflow.md`, which loads automatically.

## Commands

| For | Run |
|---|---|
| Run locally | `npm run dev` (`npx serve .`) |
| Check before every merge | `node --check app.js`, then open the app and use what changed |

## Deploy

A GitHub Actions workflow (`.github/workflows/pages.yml`) publishes the site to GitHub Pages on
every push to `main`. Confirm the run with `gh run list --limit 1` and the Pages build with
`gh api repos/Eflores89/tracker/pages/builds/latest --jq .status`.

## Guardrails

- **The data is the owner's daily history.** A schema change in Supabase needs the owner's OK, and
  must keep existing rows readable.
- `app.js` holds the Supabase **anon** key, which is public by design only while row-level
  security protects the tables. Never put a service-role key in this repo, and never disable or
  loosen the RLS policies.

## Language

UI copy and code are English. Commits and issues are in English.
