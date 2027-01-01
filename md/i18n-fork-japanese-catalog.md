# Japanese UI and Worksheet Function Help Specification

This document describes how Japanese localization works in the `ussoewwin/gridcraft` fork and which invariants must survive upstream merges.

## 1. Architecture overview

| Component | Path | Responsibility |
|---|---|---|
| Core & dialog UI catalog | `crates/ui-egui/src/i18n/ja.rs` | `CORE`, `DIALOGS`, and `EXTRA` tables (1,427 pairs, 0 duplicates) |
| Worksheet function help | `crates/ui-egui/src/i18n/ja_functions.rs` | `DESCRIPTIONS` (479 rows) and `ARGUMENTS` (283 rows), strictly sorted for binary search |
| Shared `craft-i18n` bridge | `crates/ui-egui/src/i18n/shared.rs` | `LazyLock<Arc<I18n>>` embedding `locales/ja/gridcraft.tsv` and `locales/ja/common.tsv` when `CRAFT_I18N_DIR` is set; exposes `i18n()` and `lang(Language)` |
| Language dispatch | `crates/ui-egui/src/i18n.rs` | Registers `mod ja_functions`, maps `Language::Ja` in `function_help()`, exports `shared_i18n()` and `shared_lang()` |
| Framework host sync | `crates/ui-egui/src/framework.rs` | Attaches `shared_i18n()` to `craft_host::Host` (defaulting to `Lang::EN` for deterministic tests) and updates via `Host::with_lang` inside `SheetApp::frame_input` |
| Control dialog fix | `crates/ui-egui/src/control_ui.rs` | Routes `"Edit Text"` through `app.ui.language.tr("Edit Text")` (`"テキストの編集"`) |
| Formula help tests | `crates/ui-egui/src/formula_locale.rs` | Verifies Japanese signatures and descriptions for `SUM`, `IF`, `VLOOKUP`, `SWITCH`, `LAMBDA` |

## 2. First-run language detection and font stack

- On first launch without `%APPDATA%\GridCraft\ui.json`, `apps/gridcraft/src/main.rs` sets `app.ui.language = Language::system()`, which reads `sys_locale::get_locale()` (`ja-JP` on Japanese Windows → `Language::Ja`).
- When built with `CRAFT_FONTS_DIR` and `CRAFT_FONTS_REQUIRED=1`, `crates/ui-egui/build.rs` embeds `BIZ UDPGothic Regular/Bold`, `NanumGothic Regular`, `LXGW WenKai Lite Regular`, `Noto Sans Symbols`, `Noto Sans Symbols 2`, and `Noto Sans Arabic` (excluding barred Noto CJK families per `craft_fonts_policy.rs`).
- `HanOrder::of(Language::Ja)` selects `HanOrder::Japanese`, with Windows `Yu Gothic` (`YuGothR.ttc`) as system fallback.

## 3. Canonical formula syntax preservation

Japanese UI keeps English formula names, comma separators, `TRUE`/`FALSE`, and error literals (`#N/A`, `#VALUE!`, `#DIV/0!`) canonical inside formulas, while translating autocomplete descriptions, argument names, and Function Arguments parameter descriptions.

## 4. `ja.rs` fork additions and fixes

- **`ja::CORE` fixes (4)**:
  - `Hide Columns` → `列を表示しない`
  - `Unhide Rows` → `行の再表示`
  - `Unhide Columns` → `列の再表示`
  - `Insert New Equation...` → `新しい数式の挿入…`
- **`ja::EXTRA` additions (138)**:
  - All 68 previously missing interface keys across PivotTable, printing, hyperlinks, Solver, protection, formula diagnostics, display options, and agent info.
  - All 70 Function Arguments parameter descriptions from `crates/functions/src/params.rs`.

## 5. Coverage verification contract

Run with `CRAFT_I18N_DIR` set:

```powershell
cargo xtask i18n-report
```

Required output invariants for `ja`:
- Interface strings: **`ja: 0 missing`** (out of 1,447 reference strings across 28 catalogs)
- Function help: **`ja function help: 762 rows, 0 keyed by English the function catalog no longer has`**
- Function argument help: **`ja: 0 missing`** (out of 70 keys from `crates/functions/src/params.rs`)

### Automated gate enforcement (`gridcraft_sync` `v1.1.0`)

Because `cargo xtask i18n-report` intentionally exits `0` upstream even when translations are missing or stale, `gridcraft_sync` enforces these invariants automatically during `gridcraft_gates` via `_validate_i18n_report_output`. The stage fails if:
- `craft-i18n` shared catalogs are not counted (`CRAFT_I18N_DIR` unset/invalid or `xtask` missing the `engine` feature).
- `ja` interface strings report `N > 0` missing.
- `ja function help` reports `0` rows or `S > 0` rows keyed by English sentences no longer in the function catalog.
- `function argument help` reports `M > 0` missing for `ja`.

When upstream rewords English UI labels, function descriptions, or parameter descriptions, adapt `ja.rs` and `ja_functions.rs` to the latest upstream English strings rather than keeping stale fork keys.

Because `i18n.rs::function_help_tables_are_sorted_and_unique` binary-searches `DESCRIPTIONS` and `ARGUMENTS`, both arrays in `ja_functions.rs` must remain strictly ascending (`pair[0].0 < pair[1].0`), unique, and non-empty.
