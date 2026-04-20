# OC Lead Management — Upgrade Modal Demo

Static site: a single self-contained `index.html` (all CSS, JS, and assets inlined).
No build step. No dependencies.

## Deploy to Vercel (Git-based)

1. Create a new GitHub repository (e.g. `oc-lead-management-demo`).
2. Upload the contents of this folder (or `git push` them) to the repo root.
3. Go to <https://vercel.com/new> and import the repo.
4. Framework Preset: **Other** (static). Root directory: `./`. Leave build/output settings empty.
5. Click **Deploy**. You'll get a live URL in ~15 seconds.

Any subsequent `git push` to the main branch auto-redeploys.

## Files

- `index.html` — the demo (single file, works offline, ~1.2 MB)
- `vercel.json` — minimal config (clean URLs + basic security headers)
- `README.md` — this file

## Local preview

Just open `index.html` in any modern browser — no server required.
