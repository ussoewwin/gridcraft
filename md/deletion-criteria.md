# Deletion Criteria

Cleanup runs exclusively through `gridcraft_cleanup` (`product_guard.ps1` `Invoke-ProductCleanup`). Every path removed is itemized explicitly.

## Classification table

| Category | Paths | Action |
|---|---|---|
| Build scratch | `target\debug`, `target\tmp`, `target\wasm32-unknown-unknown`, `target\release\build`, `target\release\deps`, `target\release\incremental`, `target\release\.fingerprint`, `target\release\examples` | Delete |
| Loose release intermediates | `target\release\*.d`, `target\release\*.rlib`, `target\release\.cargo-*` (excluding the 4 product filenames) | Delete |
| Root/log scratch | `target\*.log`, `.zwork`, `md\.zwork` | Delete |
| Release deliverables | `target\release\gridcraft.exe`, `target\release\gridcraft.pdb`, `target\release\gridcraft-cli.exe`, `target\release\gridcraft_cli.pdb` | **Never delete** |
| Product backup | `D:\USERFILES\GitHub\gridcraft-product-backup\*` | **Never delete** |
| Tracked files | Anything matched by `git ls-files` (including `logo.png`, `assets/`, `docs/`, `md/`) | **Never delete** |
| Shared build inputs | `D:\USERFILES\GitHub\photocraft\craft-fonts`, `D:\USERFILES\GitHub\photocraft\craft-i18n` | **Never touch** |
| Repository history | `.git\` packs | **Never delete** |

## `Invoke-ProductCleanup` 4-phase sequence

1. **Recoverability check**: confirms every one of the 4 deliverables exists in `target\release\` or `D:\USERFILES\GitHub\gridcraft-product-backup` before deleting any byte; repairs only missing or `< 50%` truncated files, then syncs the backup to the current release.
2. **Itemized deletion**: removes only the scratch directories and loose intermediate files listed above. Neither `target\` nor `target\release\` is ever deleted directly.
3. **Immediate restore**: if any deliverable disappeared or shrank relative to the backup during deletion, restores it immediately from the backup.
4. **SHA-256 assertion**: verifies all 4 deliverables exist and match the backup byte-for-byte (`product guard: 4/4 present and equal to the backup`).

## Post-cleanup check

- `git status --short` must remain clean (no tracked deletions).
- `gridcraft_disk_report` reports remaining `target\`, backup size, and `D:` free space.
