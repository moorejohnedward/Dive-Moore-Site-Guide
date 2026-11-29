# Working on Dive Moore Conditions

Dive Moore Conditions is a public phone web app (GitHub Pages) for Big Island dive sites, plus an owner-only site editor (`editor.html`) that saves to this repo through the GitHub API. Anyone can read this repo and the live site.

Security rules for every change (Claude reads these first; same rules as kht-checkin, 11/29/2026):
- Never put a key, token, password, phone number or personal email in code, tests, logs, commits or chat. Phone numbers here are public emergency and business lines only. A token that was ever pasted into a chat counts as leaked: revoke it on GitHub and make a new one. Every push is scanned (`.github/workflows/secret-scan.yml`).
- Weather, wave and tide data come from outside services and are untrusted: put them on screen only through `esc()` or `textContent`, never raw into `innerHTML`.
- Only public data services that need no key. Never add a key to the site: anything in a GitHub Pages site is public.
- The editor's GitHub token is a fine-grained token limited to this one repo (Contents: read and write), kept only in that browser. Keep the editor's Content-Security-Policy so the token can go nowhere but `api.github.com`, and keep the SRI fingerprints on anything loaded from another site (Leaflet).
- Diver reports and notes stay switched off until the site has its own database with write rules (signed-in users, size limits, owner-only deletes). Don't turn them on without that.
- `.claude/settings.json` blocks reading key files, force pushes, `--no-verify` and `sudo`. Don't work around a blocked action; ask John.
