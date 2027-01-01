# GridCraft Documentation Index

This directory holds the operational procedures, fork feature specifications, build rules, and release records for the `ussoewwin/gridcraft` fork.

## Current state (`v1.0.1`, `3b7d74a2`)

| Item | Value |
|---|---|
| Upstream base (`storytold/gridcraft`) | `d57f5d50406fccf47dc839034feb0bed576d4d48` (`0.20.0`) |
| Latest fork release tag | `v1.0.1` |
| Latest code commit | `3a0747b7` (7 bug fixes: formula parser, pie series, table autofilter, undo 0, export warnings, Japanese date/JPY, `home.deleteRows` shortcut) |
| `craft-libs` pin | `d525cf04982a102cd219b437c96f4823b831d436` |
| `egui` patch | `2bb73d8a200c75634e547460124e6ed1b280547f` |
| `winit` patch | `60d49bec0ab21a0f085dd0f89587771d42fdeda4` |
| `craft-i18n` build input | `3cce58e1cf01573ef18ab2d80680fa1678045cbb` (read-only shared checkout) |
| `craft-fonts` build input | `b076417b5880bd4154bd22f00695b1d28c6bea83` (read-only shared checkout) |

### Verified checks and release artifacts (`v1.0.1`)

| Check / Artifact | Result |
|---|---|
| `cargo fmt --all -- --check` | Pass (exit `0`) |
| `cargo xtask i18n-report` (`CRAFT_I18N_DIR`) | `ja: 0 missing` (1,447 UI strings), `ja function help: 762 rows, 0 stale`, argument help `ja: 0 missing` (70 keys) |
| `cargo clippy -p gridcraft-ui-egui -p gridcraft --all-targets -- -D warnings` | Pass (exit `0`) |
| `cargo clippy -p gridcraft-core -p gridcraft-formula -p gridcraft-engine -p gridcraft-mcp --all-targets -- -D warnings` | Pass (exit `0`) |
| `cargo test -p gridcraft-core -p gridcraft-formula -p gridcraft-mcp -- --test-threads 4` | `gridcraft-core`: `77 passed; 0 failed`, `gridcraft-formula`: `52 passed; 0 failed`, `gridcraft-mcp`: all passed |
| `cargo test -p gridcraft-engine --lib` (7 targeted tests) | `7 passed; 0 failed` |
| `cargo test -p gridcraft-ui-egui --lib -- --test-threads 4 i18n formula_locale control_ui framework` | `45 passed; 0 failed` |
| `cargo xtask layers` | `OK: 19 crates, no layering violations` |
| `cargo xtask assets` | `assets: all 33 asset files attributed in ATTRIBUTION.md` |
| `cargo xtask parity --check` | `282 / 296 catalog commands implemented (95.3%)` |
| `gridcraft.exe` | 132,018,688 B (`1F879BCDEC520013`), PE x64 GUI, delay-load `prntvpt.dll` + `opengl32.dll`, stack `0x800000` |
| `gridcraft.pdb` | 39,456,768 B (`02B2C76726C160AF`) |
| `gridcraft-cli.exe` | 31,140,352 B (`71BC51BEBE307E76`), PE x64 Console |
| `gridcraft_cli.pdb` | 14,266,368 B (`846DE0D53C2A896D`) |

### Fork markers still required after a merge (12)

`gridcraft_sync` verifies these exact markers during `gridcraft_preflight`, `gridcraft_merge`, `gridcraft_job_start`, `gridcraft_git_push`, and `gridcraft_release_publish`, and cross-checks this heading and list against `GRIDCRAFT_FORK_MARKERS`:

`msvc_opengl_delayload`, `windows_print_delayload_stack`, `shared_i18n_arc_host`, `i18n_ja_functions_wired`, `ja_functions_catalog`, `ja_complete_catalog`, `framework_host_i18n_sync`, `control_ui_edit_text_i18n`, `formula_locale_ja_tests`, `fork_brand_logo_clean`, `fork_changelog_doc`, `fork_md_docs`.

## Specifications and procedures

- [Changelog](CHANGELOG.md): fork version history and release-note links.
- [Upstream merge procedure](upstream-merge-procedure.md): ordered sync workflow, conflict resolution, verification, and release publication.
- [Build procedure](build-procedure.md): Windows x64 MSVC release build settings, embedded assets, and verification checks.
- [Build safety](build-safety.md): single-cargo machine limits, product backup guard, process checks, and non-negotiable rules.
- [Deletion criteria](deletion-criteria.md): deletable build scratch versus protected release deliverables and tracked files.
- [Japanese UI and function help catalog](i18n-fork-japanese-catalog.md): `ja.rs`, `ja_functions.rs`, `craft_host::Host` i18n wiring, font embedding, and coverage reporting.
- [GridCraft Sync MCP](gridcraft-sync-mcp.md): server architecture (`v1.2.0`), state files, safety guards (two-sided merge audit, fork-test clobber guard, `i18n-report` gate, `C:\Program Files\GridCraft` deployment), watchdog waiter, and all 15 tool specifications.
