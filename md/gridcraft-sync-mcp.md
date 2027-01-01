# GridCraft Sync MCP (`gridcraft_sync`)

`gridcraft_sync` automates upstream synchronization, fork-marker verification, single-cargo gates/tests/builds, `product_guard.ps1` cleanup, CLI MCP deployment, and 3-part GitHub releases for `ussoewwin/gridcraft`.

## 1. File layout

Installed under `C:\Users\ussoe\.gemini\config\skills\gridcraft-sync-builder\`:

| File | Role |
|---|---|
| `gridcraft_sync_mcp_server.py` | Hot-reloading multithreaded stdio JSON-RPC launcher (`importlib.reload` on `gridcraft_sync_core.py` mtime changes) |
| `gridcraft_sync_core.py` | Core tool handlers, safety guards, two-sided merge audit, fork-test clobber guard, `i18n-report` gate, Win32 process classifier, runner generator, install-dir deployer, and release pipeline (`v1.2.0`) |
| `wait_job.py` | Zero-polling Win32 waiter (`WaitForSingleObject` + `GetProcessTimes` hang watchdog, `GRIDCRAFT_HANG_SECONDS=1200`) |
| `product_guard.ps1` | Pure-.NET SHA-256 backup/cleanup/restore guard for the 4 release deliverables |
| `SKILL.md` | Agent skill definition and operational rules |
| `state/*.json` | Persistent guard state (`active-round.json`, `core-baseline.json`, `guard-flags.json`, `poll-guard.json`, `round-ledger.json`, `trusted-heads.json`) |

Registered in `C:\Users\ussoe\.gemini\config\mcp_config.json` (symlinked at `C:\Users\ussoe\.gemini\antigravity\mcp_config.json`) using `D:\USERFILES\ComfyUI\python_embeded\python.exe`.

## 2. Safety guards

- **Core integrity (`state/core-baseline.json`)**: SHA-256 verification of `gridcraft_sync_core.py` before merges, commits, jobs, pushes, and releases (fail-closed).
- **Trusted-Head registry (`state/trusted-heads.json`)**: `gridcraft_job_start` and `gridcraft_git_push` accept only HEADs recorded by `gridcraft_merge` or `gridcraft_commit_fix` (or seeded verified baseline commits).
- **Active-round procedure lock (`state/active-round.json`)**: while `status == "IN_PROGRESS"`, `gridcraft_job_start` refuses splitting out individual stages (`PROCEDURE DEVIATION REFUSED`), requiring `gridcraft_all` with `skip_passed=true`.
- **Double-work guard**: `custom_cargo` refuses `build --release` and refuses commands while `round-ledger.json` stages are unverified.
- **24-hour anti-polling guard (`state/poll-guard.json`)**: caps `RUNNING` checks at 2 per job per 24h across `gridcraft_job_status` and `gridcraft_report`; long jobs are awaited once with `wait_job.py`.
- **Two-sided merge audit (`_audit_merge_commit`)**: runs on every clean merge and `MERGE_HEAD` completion in `gridcraft_merge`, comparing the merge tree against `merge-base(P1, P2)`. Fails with `UPSTREAM REGRESSION DETECTED (dropped_upstream)` if upstream changes in `MB..P2` (excluding fork-replaced `logo.png` and `docs/brand/artcraft-*`) were silently reverted to `P1`; reports `lost_fork` if fork changes in `MB..P1` reverted to `P2` (annotating possible upstream convergence) or if any `docs/brand/artcraft-*` file reappeared; lists `dual_modified`; and emits `[UPSTREAM CONVERGENCE NOTICE]` on overlapping fork-touched files. On conflicts, each file is labeled `[dual-modified / fork-adapted]` or `[upstream-only]`.
- **Test-edit guard (`TEST EDIT REFUSED`)**: Rust-aware span check blocking added `#[ignore]` attributes or reduced assertion counts in test files and inline `#[cfg(test)]` blocks.
- **Fork-test clobber guard (`_check_fork_test_clobber` / `FORK TEST CLOBBER REFUSED`)**: enforced in `gridcraft_commit_fix` and `gridcraft_job_start` to prevent removing protected fork regression test symbols (`framework_host_carries_i18n_and_syncs_language`, `"テキストの編集"` / `app.ui.language.tr("Edit Text")`, `VLOOKUP(検索値, 範囲, 列番号, [検索方法])`) via blind file overwrites.
- **Japanese i18n coverage gate (`_validate_i18n_report_output`)**: parses `cargo xtask i18n-report` stdout inside `gridcraft_gates` (since upstream `xtask` always exits `0`) and fails the stage if `craft-i18n` shared catalogs are not counted, `ja` interface strings missing `> 0`, `ja function help` rows `== 0` or stale `> 0`, or function argument help `ja` missing `> 0`.
- **Conditional parity and keytip gates**: `gridcraft_gates` automatically runs `cargo xtask parity --check` when `docs/parity-checklist.md` exists and `cargo xtask keytips --check` when `xtask/src/keytips.rs` exists.
- **Fork-marker & README sync guard**: enforces all 12 markers in `GRIDCRAFT_FORK_MARKERS` and requires `md/README.md` to declare the exact same count and marker IDs.
- **Loopback duplicate-`Host:` probe**: 50 ms `127.0.0.1` TCP check detecting local HTTP filters that silently strip repeated `Host:` headers.
- **Fork-only 3-part tag numbering**: `next_three_part_version` considers only `v[1-9].Y.Z` tags (`v1.0.0` → `v1.0.1` ... `v1.0.9` → `v1.1.0`), ignoring upstream `v0.*` and `*-nightly.*` tags.
- **Install-directory deployment (`gridcraft_deploy_install`)**: deploys all 4 release deliverables (`gridcraft.exe`, `gridcraft.pdb`, `gridcraft-cli.exe`, `gridcraft_cli.pdb`) from `target\release\` into `C:\Program Files\GridCraft`. Uses a SHA-256 fast path (skips copying when already 4/4 identical), locked-file rotation (`*.old.<ts>.<pid>`), a pure-ASCII PowerShell UAC elevation fallback (`Start-Process -Verb RunAs -PassThru -Wait`), fail-closed post-copy 4/4 SHA-256 verification, and live headless MCP e2e verification against `C:\Program Files\GridCraft\gridcraft-cli.exe`.

- **Push fallback**: `run_git_push` falls back non-interactively to Windows Git Credential Manager (`credential.https://github.com.helper=manager`, `GCM_INTERACTIVE=never`, `GIT_TERMINAL_PROMPT=0`) if `gh` lacks `workflow` scope.

## 3. MCP tools (15)

| Tool | Purpose |
|---|---|
| `gridcraft_preflight` | Full precondition check (HEAD, remotes, `craft-fonts`/`craft-i18n`, disk, processes, backup, loopback HTTP, next tag, 12/12 markers, README sync). |
| `gridcraft_merge` | Trusted `origin/main` sync, `fetch upstream main --no-tags`, merge (or complete `MERGE_HEAD`), conflict labeling (`[dual-modified / fork-adapted]` / `[upstream-only]`), marker check, two-sided merge audit, trusted-head registration. |
| `gridcraft_commit_fix` | Deletion-safe staging, `TEST EDIT REFUSED`, `FORK TEST CLOBBER REFUSED`, `rustfmt --edition 2024`, commit as `ussoewwin`, trusted-head registration. |
| `gridcraft_job_start` | Launch `gridcraft_all`, `gridcraft_gates`, `gridcraft_targeted_tests`, `gridcraft_workspace_tests`, `gridcraft_build_release`, or `custom_cargo` with `CARGO_BUILD_JOBS=4` and `DEBUG=0`. |
| `gridcraft_job_status` | Single-shot job status (`wait_seconds` `0..=30`), deduplicated error catalog, and diagnostics. |
| `gridcraft_job_kill` | Force-kill hung job process tree (`taskkill /F /T /PID`) and mark `FAILED`. |
| `gridcraft_cleanup` | Run `product_guard.ps1` `Invoke-ProductCleanup` and verify 4/4 SHA-256 integrity. |
| `gridcraft_sync_mcp` | Install `target\release\gridcraft-cli.exe` → `~/.cargo/bin/gridcraft-cli.exe` (rotating locked handles) and run headless stdio JSON-RPC e2e (`evaluate_formula` `=SUM(1,2,3)` → `6`). |
| `gridcraft_deploy_install` | Deploy all 4 release deliverables → `C:\Program Files\GridCraft` (SHA-256 fast path, locked-file rotation, pure-ASCII UAC elevation fallback), verify 4/4 SHA-256 match, and run headless MCP e2e. |
| `gridcraft_git_push` | Safe push of `main` to `origin` with dirty/trusted/marker/remote verification and GCM fallback. |
| `gridcraft_release_prepare` | Compute next 3-part tag, merge shortstat, ledger status, backup check, and validated release-notes draft. |
| `gridcraft_release_publish` | Verify markers, ledger ancestry, backup SHA-256, clean tree, notes; create annotated tag, push, publish GitHub Release, and verify byte-equal API read-back. |
| `gridcraft_release_finalize` | Canonical single-call release flow: `cleanup` → `sync_mcp` → `git_push` → `release_publish` → `deploy_install` (`C:\Program Files\GridCraft`; supports `dry_run=true`). |
| `gridcraft_report` | Single-line job progress summary (`head=`, `attempt=`, `slow_hang_warning=`, `tail=`). |
| `gridcraft_disk_report` | Sizes of `target\`, backup directory, and `D:` free space. |
