# Upstream Merge Procedure

This document defines the ordered workflow for synchronizing `ussoewwin/gridcraft` (`origin/main`) with `storytold/gridcraft` (`upstream/main`) using the `gridcraft_sync` MCP server.

## 1. Remotes and branch policy

| Remote | Repository | Usage |
|---|---|---|
| `origin` | `https://github.com/ussoewwin/gridcraft.git` | Fork destination (`main` and annotated tags `v1.x.y`) |
| `upstream` | `https://github.com/storytold/gridcraft.git` | Read-only upstream source (`fetch upstream main --no-tags`) |

- Upstream `v0.*` and `*-nightly.*` tags are never fetched into fork numbering.
- Fork release tags follow a three-part series (`v1.0.0` → `v1.0.1` ... `v1.0.9` → `v1.1.0`) independently of `Cargo.toml`'s upstream version (`0.20.0`).
- `Cargo.toml` and `Cargo.lock` versions are not rewritten to match fork tags.

## 2. Core principle: adapt fork to upstream evolution

Merging `upstream/main` is not a mechanical file combination; the goal is to adopt upstream evolution while keeping fork functionality adapted to the new structure:

1. **Keep upstream architecture and API design intact.** Never revert upstream APIs, modules, types, or tests to accommodate older fork code.
2. **Never blindly apply `--ours`, `--theirs`, or `git checkout upstream/main -- <file>`.** On `[dual-modified / fork-adapted]` files, rebase only the fork delta onto upstream's updated code.
3. **Retire duplicates on upstream convergence.** When upstream adopts a fork fix or Japanese translation, keep upstream's implementation and retain only the remaining fork-specific delta.
4. **Preserve both upstream and fork tests.** Weakening, deleting, or `#[ignore]`-ing upstream tests triggers `TEST EDIT REFUSED`. Removing protected fork regression symbols (`framework_host_carries_i18n_and_syncs_language`, `"テキストの編集"` / `app.ui.language.tr("Edit Text")`, `VLOOKUP(検索値, 範囲, 列番号, [検索方法])`) triggers `FORK TEST CLOBBER REFUSED`.

### Concrete GridCraft adaptation scenarios

| Upstream change | Wrong action | Required adaptation |
|---|---|---|
| `ja.rs` or `ja_functions.rs` English wording changes or new functions/arguments are added | Blindly keeping old fork rows (`--ours`) or dropping fork rows (`--theirs`) | Update keys/rows to the new upstream English wording, keep arrays strictly sorted and unique, and pass the `gridcraft_gates` `i18n-report` zero-missing / zero-stale gate. |
| `craft-i18n` upstream adds translations for strings currently in `ja::EXTRA` | Keeping duplicate stale entries forever | Keep `craft-i18n` shared entries as the primary source and retire superseded duplicates only after `cargo xtask i18n-report` confirms `ja: 0 missing`. |
| `framework.rs` or `craft_host::Host` builder API changes | Reverting `framework.rs` to an older signature | Adapt `.i18n(crate::i18n::shared_i18n())` and `self.framework_host.with_lang(target_lang)` onto the new `Host` API while preserving `framework_host_carries_i18n_and_syncs_language`. |
| `control_ui.rs` refactors dialog labels or tests | Blindly checking out `upstream/main -- control_ui.rs` | Keep upstream's dialog structure and re-apply `app.ui.language.tr("Edit Text")` along with the `"テキストの編集"` assertion. |
| `docs/brand/artcraft-*` assets reappear or change upstream | Restoring upstream ArtCraft trademarks | Keep `docs/brand/LICENSE-brand.txt` and fork `logo.png`; remove any reappeared `docs/brand/artcraft-*` files (flagged in `lost_fork`). |
| `apps/gridcraft/build.rs` or `.cargo/config.toml` changes linker flags | Overwriting upstream linker flags wholesale | Merge upstream linker additions while retaining `MAIN_STACK`, `/STACK:`, `/DELAYLOAD:prntvpt.dll`, `/DELAYLOAD:windows.data.pdf.dll`, `/DELAYLOAD:opengl32.dll`, and `delayimp.lib`. |

## 3. Ordered steps

1. **Preflight (`gridcraft_preflight`)**
   - Verify core integrity, clean working tree, `craft-fonts` and `craft-i18n` checkouts, `D:` free space, zero active cargo processes, repo-scoped GridCraft process status, 4/4 backup integrity, loopback duplicate-`Host:` check, next 3-part tag, and 12/12 fork markers plus `md/README.md` sync.
2. **Merge (`gridcraft_merge`)**
   - Syncs `origin/main` (trusted fast-forward only), fetches `upstream/main --no-tags`, and runs `git merge --no-ff --no-edit upstream/main` as `ussoewwin`.
   - If conflicts occur, each conflicted file is labeled `[dual-modified / fork-adapted]` or `[upstream-only]` with conflict resolution guidance. Resolve each conflict keeping upstream evolution and all 12 fork markers, then call `gridcraft_merge` again to validate conflict markers, check balanced Rust delimiters, commit `MERGE_HEAD`, and register the merge commit in `state/trusted-heads.json`.
   - Runs a two-sided merge audit (`_audit_merge_commit`) against `merge-base(P1, P2)` on both clean merges and completed `MERGE_HEAD` merges: fails on `dropped_upstream` (`UPSTREAM REGRESSION DETECTED (dropped_upstream)`, excluding fork-replaced `logo.png` and `docs/brand/artcraft-*`) and `lost_fork` (including reappeared `docs/brand/artcraft-*`), lists `dual_modified`, and emits `[UPSTREAM CONVERGENCE NOTICE]` for overlapping fork-touched files.
3. **Repair and commit (`gridcraft_commit_fix`)**
   - Fix any post-merge compile, clippy, formatting, or fork-adaptation issues in one pass.
   - Commit repairs strictly via `gridcraft_commit_fix` (`auto_fmt=true`, deletion-safe staging, `TEST EDIT REFUSED`, `FORK TEST CLOBBER REFUSED`, author `ussoewwin`).
4. **Full pipeline (`gridcraft_job_start` with `job_type="gridcraft_all"`, `skip_passed=true`)**
   - Stages executed sequentially under `CARGO_BUILD_JOBS=4`, `CARGO_PROFILE_DEV_DEBUG=0`, `CARGO_PROFILE_TEST_DEBUG=0`, `CARGO_INCREMENTAL=0`:
     1. `gridcraft_gates`: `cargo fmt --all -- --check`, `cargo xtask i18n-report` (validated by `_validate_i18n_report_output` for zero missing/stale `ja` entries), `cargo clippy -p gridcraft-ui-egui -p gridcraft --all-targets -- -D warnings`, `cargo xtask layers`, `cargo xtask assets`, plus `cargo xtask parity --check` (when `docs/parity-checklist.md` exists) and `cargo xtask keytips --check` (when `xtask/src/keytips.rs` exists)
     2. `gridcraft_targeted_tests`: `cargo test -p gridcraft-ui-egui --lib -- --test-threads 4 i18n formula_locale control_ui framework`
     3. `gridcraft_workspace_tests`: `cargo nextest run --workspace --no-fail-fast --test-threads 4`
     4. `gridcraft_build_release`: `cargo build --release --locked -p gridcraft -p gridcraft-cli`
   - Wait for completion by launching the returned `wait_job.py` command once via `run_command(WaitMsBeforeAsync=500, IsDaemon=false)`. Do not poll in a loop.
5. **Finalize release (`gridcraft_release_finalize`)**
   - Runs `gridcraft_cleanup` (`product_guard.ps1`), `gridcraft_sync_mcp` (`~/.cargo/bin/gridcraft-cli.exe` install + headless JSON-RPC e2e), `gridcraft_git_push`, `gridcraft_release_publish` (annotated tag, push, GitHub Release creation, byte-equal API read-back verification, and `active-round.json` → `COMPLETED`), and finally `gridcraft_deploy_install` (copies all 4 release deliverables to `C:\Program Files\GridCraft` with SHA-256 fast path, locked-file rotation, pure-ASCII UAC elevation fallback, 4/4 SHA-256 verification, and headless MCP e2e verification).
   - Update `md/CHANGELOG.md` and `md/README.md` with exact measured counts, hashes, and sizes before publishing.
6. **Final state**
   - `git status --short` is empty.
   - `target\release\` holds only the 4 release deliverables matching `D:\USERFILES\GitHub\gridcraft-product-backup`.
   - `active-round.json` reports `COMPLETED`.
