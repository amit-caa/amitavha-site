# amitavha.com

Static personal landing page for Amit Mukherjee. Single self-contained
`index.html` (inline CSS/SVG/JS; fonts via Google Fonts CDN).

## Hosting
Served free via **Cloudflare Pages** (no build step — output is the repo root).
Any push to `main` auto-deploys. Custom domain: `amitavha.com`.

## Edit
Edit `index.html` and push. That's it.

## Pages
- `/` is `index.html`.
- `/planner/` is `planner/index.html`, the Household Financial Planner page.
  Its download, `planner/Household_Financial_Planner_Sample.xlsx`, holds
  invented sample data only. The file has an Excel open password
  (AES-256 encryption); visitors ask Amit for it on LinkedIn. Never commit
  the password or an unencrypted copy of the workbook.
