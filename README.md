# Spend Insights

A Next.js replacement for the earlier prototype, focused on a richer monthly insights dashboard with custom charts, budgeting, and investment tracking.

## What It Includes

- Monthly KPI strip for income, expenses, planned budget, and net flow
- Custom month-comparison charts instead of default utility charts
- Income/expense category toggle with stronger visual hierarchy
- Editable monthly budgets with live variance feedback
- Dedicated investment progress visualization
- Filterable transaction explorer

## Local Run

```bash
npm install
npm run dev
```

Then open `http://localhost:3000`.

## Deploy To Vercel

1. Push this folder to GitHub.
2. In Vercel, create a new project and import that repository.
3. Vercel should auto-detect this as a Next.js project from `package.json`.
4. Keep the default build settings unless you intentionally change the app structure.
5. Deploy.

This repo includes a `.vercelignore` file so the older Python prototype files, local database, and tests are not uploaded as part of the Vercel deployment context.

## Notes

- This workspace does not currently have Node.js installed, so the app could not be executed here after scaffolding.
- The dashboard is implemented with App Router and plain React/CSS/SVG components, without a charting dependency.
- Existing Python prototype files are still present in the repo as reference material, but the intended app entrypoint is now the Next.js app.
