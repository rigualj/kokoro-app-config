# Kokoro App Public Config Repo

This lightweight public repository hosts `config.json` via **GitHub Pages** so the iOS app automatically picks up new seasonal Google Sheets without requiring an App Store update.

## Setup (2 minutes)

1. Push the contents of this folder to a **public** GitHub repo (e.g. `kokoro-app-config`).
2. In GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch** → choose `main` / `/ (root)` → **Save**.
3. Your live config URL is:
   `https://rigualj.github.io/kokoro-app-config/config.json`
4. Paste that URL into:
   - `KokoroDataCatalog.defaultRemoteConfigURLString` in the iOS app (for all future builds), or
   - **Club → Live Data Source → Remote Config JSON URL** inside the running app to test immediately.

## Rolling Over to Next Season

Edit `config.json` (update `"season"` and each program's `"spreadsheetID"`), commit, and push. Every installed phone picks up the new season on its next launch.
