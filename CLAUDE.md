# Bookmark & History Backup

Chrome/Edge MV3 extension. Code in `extension/`, no build step.

## Rules
- Code, UI text, README, commits and release notes are in English.
  Only the context menu is localized (English, German). No further locales.
- Discuss new mechanisms (API, permission, architecture, storage) before
  building them. Small fixes can go straight in.
- Warn before any change that could slow down the settings page or the add-on.
- Do not add an offscreen document without discussing it first.

## Versions and releases
- Every change to code in `extension/` bumps `version` in
  `extension/manifest.json`, release or not: `YYYY.M.D`, plus a fourth
  component for further changes on the same day. README changes need no bump.
- Tags pad each component to two digits: `2026.11.23.1` -> `v2026.11.23.01`.
- Build the ZIP with `python tools/build-release.py`.
- Merging `releases/<version>.md` into main publishes that release
  (`.github/workflows/release.yml`). First line `# <version> — <title>`, then the
  notes. Add that file only when asked to release.

## UI decisions
- Activity log: one line per run, grey for success, red only for failures
  and drops.
- The statistics box stays collapsed and costs nothing until opened.
- No hint about keeping the settings tab open.

## Testing
- Serve the repo root over http with `Cache-Control: no-store` and open
  `test/selftest.html`. Read the rendered result lines, not the page source.
- `test/preview.html` shows the settings page with a stubbed browser API.

## Privacy
- This repo is public. Never commit `DB/`, `*.pem`, exported history or logs,
  or personal data.
