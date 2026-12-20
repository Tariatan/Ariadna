# SQLite catalog and recovery

## Current storage contract

The WPF application uses `Ariadna.Storage` and direct `Microsoft.Data.Sqlite` commands. The catalog has application ID `0x41524941` and schema version 2. Startup refuses missing files, foreign databases and unsupported schema versions. The shared `Person` table identifies external portraits. `Xxx` and `XxxCast` provide the fifth collection. Current package versions are in project files and their checked-in dependency locks.

Catalog creation enables WAL. Connections use synchronous FULL, a five-second default command timeout and no pooling. A named mutex serializes complete-entry and image writes. Metadata and selected relationships save in one transaction. Preserve unchanged relationship IDs and duplicate rows. See [design decisions](DECISIONS.md) for the identity and recovery constraints.

Text uses the registered `ARIADNA` en-US case-insensitive collation and Unicode-aware literal search. Search treats `%` and `_` literally. Sort order can differ from the former SQL Server collation. Generic SQLite tools do not register the custom collation automatically.

## Image ownership

- Each collection has its own image root. Poster PNGs use extensionless `{id}` filenames. Games use `{id}{PreviewSuffix}1` through `{id}{PreviewSuffix}4` for previews. XXX uses `{id}{PreviewSuffix}1` for its single screenshot. The suffix defaults to `_preview`. An empty `XxxPostersRootPath` defaults to `xxx` beside the database.
- Shared portraits are 200×300 PNGs named `{personId}.png` under `PeoplePortraitsRootPath`. The schema-2 portrait reset intentionally discarded embedded portraits. A missing portrait displays `?` until a replacement is saved.
- Image edits remain pending until Save. Entry removal commits the database deletion before removing entry-owned image files. Shared people and portraits remain. If file deletion fails, check for leftover files separately. The save journal does not undo removal.

## Interrupted saves

Images stage beside the catalog with durable old and new copies and a flushed journal. Promotion precedes the database commit. A commit token lets recovery restore old images after an interrupted save or retain images after a successful commit. Startup or the next save removes completed journals. Keep the catalog and recovery journals on local storage with all configured asset folders accessible. Never delete nonempty journals manually. Rollback may need them.

**Resolve pending saves before relocating the catalog.** Each `.ariadna-save-*/journal.json` records absolute image destinations. Opening a relocated copy with an unresolved journal can overwrite or delete files at the original paths, even after changing the configured roots. Preserve the complete dataset and recover at the original location when possible. If recovery cannot finish, keep the copy closed and retain the journals for investigation.

## Configuration and isolated checks

Use `Ariadna/App.config` for the catalog and asset roots. For disposable checks, set both overrides to a synthetic catalog and disposable asset directory.

```powershell
$env:ARIADNA_CATALOG_PATH = 'C:\Ariadna-QA\catalog.sqlite'
$env:ARIADNA_ASSET_ROOT = 'C:\Ariadna-QA\assets'
```

The overridden asset root contains `movies`, `documentary`, `games`, `library`, `people` and `xxx`. These overrides leave discovery roots and stored media paths unchanged. Use disposable media paths for discovery and removal checks. Deleting media can recursively delete the directory referenced by an entry. Remove both overrides to return to normal configuration.

## Backup and restore

The former migration CLI is retired. This repository has no replacement backup CLI.

On an existing schema-2 catalog, startup recovers pending saves before applying updates. When needed, it creates an integrity-checked database backup beside the catalog before adding the XXX tables (`.before-xxx-<id>.sqlite`) or renaming Postapocalypse to Dystopian (`.before-dystopian-<id>.sqlite`). These backups depend on the matching external assets.

1. Let startup and recovery finish successfully. Close Ariadna and all other catalog connections. Keep writers stopped until the backup is complete.
2. Copy the complete catalog directory, every configured asset root and the application configuration into a new backup directory. Protect the configuration because it may contain credentials. Keep any SQLite WAL/SHM files and recovery journals with the database. Copying only the live main SQLite file can miss committed data. SQLite's backup API captures the database only.
3. Keep the backup unchanged. With Ariadna closed, restore the database and matching assets into new, separate directories. Never merge restored images into existing folders. Configure all paths together. Schema 1 requires a compatible retained executable.
4. Check for [unresolved journals](#interrupted-saves) before opening a relocated copy. Verify all five collections, details, posters, previews, screenshots and portraits on the restored schema-2 copy before accepting new edits.

The storage integration suite checks real-provider queries, transactions, integrity and interrupted-image recovery. Verify each filesystem backup by restoring a copy.
