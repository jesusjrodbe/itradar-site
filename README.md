# itradar-site

Static publication of **Radar IT Canadá** — a measured snapshot of the Canadian IT job
market (which roles, skills and salaries the market actually asks for), served at
**https://itradar.ca**.

## This repo is generated output — do not edit by hand

Everything here is produced by the private pipeline `canada-it-job-market` and copied in by
its deploy step. Editing files here directly will be **overwritten** on the next deploy and
will cause the published page to disagree with the pipeline (the drift bug this project has
been bitten by before). If a number or the layout is wrong, fix it in the private pipeline
and redeploy.

Contents:

| File                  | What it is                                                        |
| --------------------- | ----------------------------------------------------------------- |
| `index.html`          | The self-contained dashboard (data inlined; no external requests) |
| `dashboard_data.json` | The aggregates the page renders (counts, %, medians with their n) |
| `CNAME`               | Custom domain for GitHub Pages (`itradar.ca`)                     |
| `.nojekyll`           | Serve files as-is (no Jekyll processing)                          |

## How it is published

- **Hosting:** GitHub Pages, from the `main` branch, root folder (`/`).
- **Domain:** `itradar.ca` (custom domain via the `CNAME` file + DNS at Cloudflare).
- **Deploy:** the private pipeline runs `jobs/deploy_site.py`, which rebuilds the page from
  its template + data, runs an honesty gate, then copies `index.html` +
  `dashboard_data.json` here and pushes.

## What is deliberately NOT here

No collectors, no API keys, no `.env`, no database, no pipeline code, and no raw job-posting
text — only aggregated, non-identifying figures. The public artifact reveals results, never
the methods or credentials used to gather them.
