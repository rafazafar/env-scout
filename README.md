# env-scout

A tiny **client-side** `.env` sanity checker.

Paste a `.env` file and it will:
- flag likely secrets / footguns (duplicate keys, PUBLIC_ leaks, url creds)
- generate a safer `.env.example`
- suggest `.gitignore` additions

No backend. Nothing is uploaded.

## Local use
Just open `index.html` in a browser.

## GitHub Pages
This repo is intended to be served via GitHub Pages.

## Notes
This is heuristic-based. Treat it as a helpful lint tool, not a security guarantee.
