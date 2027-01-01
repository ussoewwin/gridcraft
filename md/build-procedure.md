# Windows x64 Release Build Procedure

This document specifies the exact Windows x64 MSVC release build settings, embedded build inputs, and verification steps for `gridcraft.exe` and `gridcraft-cli.exe`.

## 1. Environment preparation

Clear leaking developer-shell compiler variables before invoking `cargo` so MSVC detection and C dependencies behave consistently:

```powershell
foreach ($v in @('INCLUDE','LIB','CL','_CL_','CC','CXX','CFLAGS','CXXFLAGS','RUSTFLAGS','CARGO_TARGET_DIR','CARGO_TARGET_X86_64_PC_WINDOWS_MSVC_RUSTFLAGS')) {
  Remove-Item "Env:$v" -ErrorAction SilentlyContinue
}
$env:CARGO_BUILD_JOBS = '4'
$env:CARGO_INCREMENTAL = '0'
$env:CARGO_PROFILE_DEV_DEBUG = '0'
$env:CARGO_PROFILE_TEST_DEBUG = '0'
$env:GRIDCRAFT_BUILD_CHANNEL = 'stable'
$env:GRIDCRAFT_REQUIRE_WINRES = '1'
$env:CRAFT_FONTS_DIR = 'D:\USERFILES\GitHub\photocraft\craft-fonts'
$env:CRAFT_FONTS_REQUIRED = '1'
$env:CRAFT_I18N_DIR = 'D:\USERFILES\GitHub\photocraft\craft-i18n'
$env:CRAFT_I18N_REQUIRED = '1'
```

`CRAFT_FONTS_DIR` and `CRAFT_I18N_DIR` resolve to local `gridcraft\craft-fonts` / `gridcraft\craft-i18n` when present, otherwise to the read-only shared checkouts under `D:\USERFILES\GitHub\photocraft`.

## 2. MSVC hardening (committed in repository)

- **`.cargo/config.toml`**: delays loading `opengl32.dll` (`-Clink-arg=/DELAYLOAD:opengl32.dll`, `-Clink-arg=delayimp.lib`) on Windows MSVC so DX12/Vulkan launches avoid eager OpenGL load/exit overhead.
- **`apps/gridcraft/build.rs`**:
  - Delays loading `windows.data.pdf.dll` and `prntvpt.dll` (`delayimp.lib`) so stripped Windows images lacking print-only DLLs still launch (`windows.data.pdf.dll` may emit `LNK4199` when unreferenced and guards against future transitive imports).
  - Reserves an 8 MiB main-thread stack (`/STACK:8388608` on MSVC, `-Wl,--stack,8388608` on GNU) matching Linux and macOS.
  - Embeds `assets/app-icon/gridcraft.ico` and `VERSIONINFO` (`ProductName=GridCraft`, `FileDescription=GridCraft spreadsheet`, `ProductVersion=0.20.0`) via `winresource`, failing the build if `GRIDCRAFT_REQUIRE_WINRES=1` and resource compilation fails.

## 3. Release build command

```powershell
cargo build --release --locked -p gridcraft -p gridcraft-cli
```

Expected build outputs inside `target\release\`:
- `gridcraft.exe` (PE `0x8664`, Subsystem `2` — Windows GUI)
- `gridcraft.pdb`
- `gridcraft-cli.exe` (PE `0x8664`, Subsystem `3` — Console)
- `gridcraft_cli.pdb`

Expected non-fatal build warnings:
- `craft-fonts: not embedding Noto Sans CJK SC Regular (repository asset policy)` — `crates/ui-egui/src/craft_fonts_policy.rs` excludes Noto CJK and embeds `LXGW WenKai Lite` for native Simplified Chinese and `BIZ UDPGothic Regular/Bold` for Japanese.
- `LINK : warning LNK4199: /DELAYLOAD:windows.data.pdf.dll` — emitted while no dependency directly imports `windows.data.pdf.dll`.

## 4. Verification checklist

1. Record byte sizes, timestamps, and SHA-256 hashes of `gridcraft.exe` and `gridcraft-cli.exe`.
2. Confirm PE headers (`Machine = 0x8664`; Subsystem `2` for GUI, `3` for Console) and `VersionInfo` (`ProductName = "GridCraft"`, not `"GridCraft Nightly"`).
3. Run `dumpbin /dependents target\release\gridcraft.exe` and confirm `prntvpt.dll` and `opengl32.dll` appear under **delay load dependencies** rather than load-time dependencies.
4. Run `dumpbin /headers target\release\gridcraft.exe` and confirm `800000 size of stack reserve` (8 MiB).
5. CLI smoke tests:
   - `.\target\release\gridcraft-cli.exe --version` (exit `0`).
   - `.\target\release\gridcraft-cli.exe eval '=SUM(1,2,3)'` → `6` (exit `0`).
6. Live GUI smoke test (using `--control <port> --control-token <64-hex>`): confirm window opens, `ui.inspect` reports `"language": "ja"` on a `ja-JP` host, `app.quit` exits with code `0`, and `%APPDATA%\GridCraft\logs\gridcraft.log` contains zero `craft-i18n` or font warnings.
7. Update backup via `product_guard.ps1` `Update-ProductBackup` and run `gridcraft_cleanup`.

## 5. Scope separation

- Full upstream syncs and full releases run `gridcraft_all` (gates + targeted tests + workspace nextest + release build).
- Isolated single-crate fixes run only that crate's `fmt --check`, `clippy -p <crate> --all-targets -- -D warnings`, targeted unit tests, and the release build.
