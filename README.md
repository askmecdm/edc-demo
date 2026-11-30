# edcentra · Clinical EDC demo

Interactive demo of the edcentra clinical EDC platform, served at **https://edc.blankfil.com**.

## What this is

- A **browser-only demo** with sample data (study ONCO-2741). Nothing is sent to a server.
- Each visitor gets their own copy of the sample study, saved in their own browser.
  "Reset all test data…" in the profile menu restores the original sample.
- Emails are simulated and appear under **EDC notifications** after signing in.
- **Do not enter real patient data.** This demo has no server-side security, backups or validated audit trail.

Sample accounts use the password `Test@123` (listed on the sign-in screen).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (screens and logic) |
| `support.js` | Small runtime that renders the app; loads React 18.3.1 from unpkg.com |
| `CNAME` | Custom domain for GitHub Pages: `edc.blankfil.com` |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Hosting on GitHub Pages

1. Repository **Settings → Pages**: Source **Deploy from a branch**, branch **main**, folder **/ (root)**, Save.
2. Custom domain fills in from `CNAME` (`edc.blankfil.com`).
3. At Squarespace (Domains → blankfil.com → DNS), add a **CNAME** record: host `edc`, data `askmecdm.github.io`.
4. When GitHub shows "DNS check successful", tick **Enforce HTTPS**.

## Updating

Replace `index.html` with a newer export of the app and push to `main`. GitHub Pages republishes within a minute or two.
