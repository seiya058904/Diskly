# Diskly

Minimal Windows disk-change scanner: a small Tauri window scans fixed disks and opens an offline HTML report. Fewer features is the goal.

## Non-Bending Rules
- **Read-only**: never delete or modify user files. `crates/diskly-core/tests/read_only_guard.rs` blocks Diskghost's delete paths; own-file removal lives solely in `Store::remove_own_file`.
- **No network**: no accounts, telemetry, built-in AI, or background service (the AI feature copies text).
- **Unknown ≠ zero**: unreadable folders, missing disks, or cancelled scans never count as freed space; scans across engines or formats are not compared at folder level.
- **Zero scan markup**: populate report text via `textContent`, keep data in inert JSON, enforce hash-only CSP; never use `innerHTML` or inline handlers.
- **<50 MB lifetime cap**: binary + WebView2 folder + data combined (`Store::enforce`). Every persisted item needs a bound and a test.
- **Minimal upstream diff**: touch `crates/diskghost-core` only with evidence and smallest diff, recorded in `NOTICE` (`upstream` = Diskghost).

## UX & Architecture
- Answer "what is big?" first (biggest files/folders/kinds; freed space stays collapsed). True-black iOS feel: transform/opacity only, real `backdrop-filter` only on overlays over moving content (bar/sheet/tooltip, never panels); measure smoothness with `scripts/e2e/smooth.mjs`. Fastest scan is default (no scan-mode prompt).
- Map: `crates/diskly-core` (volumes, scan, store, diff, report; `src/insights.rs` computes top insights once), `report/lib.js` (sole place for diff arithmetic/map/forecast/copy), `report/report.js`, `app/ui` (`tokens.css` shared), `app/src-tauri`, `docs/benchmarks` (read before tuning threads/comparison).

## Checks & Field Gotchas
- `cargo fmt --all --check` · `cargo clippy --workspace --all-targets -- -D warnings` · `cargo test --workspace` · `node --test report/lib.test.js` · `./scripts/e2e/build-demo.ps1 -Out <dir>` · `node scripts/e2e/report.e2e.mjs <dir> <shots>`
- Measured thread limit: 4 walk threads/volume (more is slower). Keep `main.rs` WebView2 flags (~2 MB vs 75 MB auto-downloads).
- Open reports via `http` handler, not `.html` association (can be unset and still report success). UAC prompts time out as refusal after ~2 min and flash in taskbar if unfocused; nothing may expire while open.
- `DISKLY_DATA_DIR` must end in `Diskly\Data`; always isolate tests with `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` (preserving app flags).
- **Live-disk E2E, visual checks & release tagging**: load `.claude/skills/diskly-e2e-and-release/SKILL.md`.
