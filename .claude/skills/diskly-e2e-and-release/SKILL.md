---
name: diskly-e2e-and-release
description: Use when running Diskly real-disk E2E/UAC tests, capturing UI/report visuals over DevTools, or cutting/verifying a Diskly GitHub release.
---

# Diskly Live E2E, Visuals & Release

## Live-Disk E2E & Visual Checks
- `scripts/e2e/app.e2e.mjs` runs against real disks (`basic` / `browser` unattended; `uac-*` require manual Windows UAC answers). Because UAC hides instructions, infer outcomes from run records (`finished_at - started_at - seconds` = wait).
- `DISKLY_DATA_DIR` must end in `Diskly\Data` (WebView2 folder sits beside it); pass `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` including the app's own flags so real user history stays untouched.
- Benchmark scan times with `crates/diskly-core/examples/measure.rs`. Inspect UI via `scripts/e2e/look.mjs` & `shots.mjs` (report) and `capture-window.ps1` (window); scripts drive Chromium over DevTools because Playwright MCP blocks `file:` URLs.

## Release & Tagging Safety
- Commit in single-purpose steps; never force-push.
- **NEVER run `git push --tags`**: this repo contains upstream Diskghost tags (`v0.1.0`–`v0.12.0`) colliding with Diskly versions. Push release tags explicitly after owner approval (with version + test results reported first): `git push origin <commit>:refs/tags/vX.Y.Z`.
- Always pass `--repo seiya058904/Diskly` to `gh` (it may default to `upstream`).
- Pushing `v*` builds a draft release; download CI artifacts and run `app.e2e.mjs basic` before publishing (CI checks out CRLF, so CI builds can differ from local).
- Never commit real scan outputs or screenshots of real reports: regenerate README screenshots only from `scripts/demo/demo-data.js` via `scripts/e2e/readme-shots.mjs`.
