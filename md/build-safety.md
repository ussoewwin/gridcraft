# Build Safety Rules

These rules protect build integrity, machine stability, and release deliverables for `ussoewwin/gridcraft`.

## 1. Machine load discipline

- **One cargo command at a time.** Never run builds, clippy, tests, nextest, or xtask concurrently.
- **Cap parallelism at `CARGO_BUILD_JOBS=4`.** Test runs pass `--test-threads 4`.
- **Disable incremental/debug bloat in CI-style builds:** `CARGO_INCREMENTAL=0`, `CARGO_PROFILE_DEV_DEBUG=0`, `CARGO_PROFILE_TEST_DEBUG=0`.

## 2. Deliverable protection (`product_guard.ps1`)

The four release deliverables in `target\release\` are never deleted during cleanup:
- `gridcraft.exe`
- `gridcraft.pdb`
- `gridcraft-cli.exe`
- `gridcraft_cli.pdb`

Backup directory: `D:\USERFILES\GitHub\gridcraft-product-backup`.

`product_guard.ps1` enforces:
1. Pre-cleanup verification that all 4 files exist in `target\release\` or the backup directory.
2. Truncation repair (`REPAIRED`) only when a file is missing or strictly smaller than **50%** of the backup size; legitimately smaller fresh builds update the backup instead of being overwritten by an older release.
3. Itemized scratch deletion only (`target` and `target\release` themselves are never passed to `Remove-Item`).
4. Post-cleanup SHA-256 verification across all 4 files (`product guard: 4/4 present and equal to the backup`).

## 3. Process safety

- `classify_gridcraft_processes` uses Win32 `QueryFullProcessImageNameW` against the repository path.
- Never kill a running user `gridcraft.exe` session; release builds refuse while a repo-local `gridcraft.exe` is running.
- Installed `~/.cargo/bin/gridcraft-cli.exe` MCP workers are classified as non-blocking (`installed_mcp_cli`); `gridcraft_sync_mcp` rotates locked handles to `.old.<ts>.<pid>` before copying the updated binary.
- External `gridcraft.exe` installations outside the repository do not falsely block repo builds; unresolved image paths fail closed.

## 4. Shared read-only checkouts

- `D:\USERFILES\GitHub\photocraft\craft-fonts` and `D:\USERFILES\GitHub\photocraft\craft-i18n` are treated strictly as **read-only** build inputs when GridCraft does not maintain local clones. Never write, reset, or fetch inside `D:\USERFILES\GitHub\photocraft`.

## 5. Forbidden operations

- Deleting `target\` or `target\release\` recursively as a whole.
- Running `git push --force` or force-moving published tags (`git tag -f`).
- Weakening, deleting, or adding `#[ignore]` to upstream tests (`TEST EDIT REFUSED`).
- Bypassing `state/core-baseline.json`, `state/trusted-heads.json`, or `state/poll-guard.json`.
- Running `cargo build --release` via `custom_cargo`.
- Editing `Cargo.toml` / `Cargo.lock` versions to match fork release tags.
