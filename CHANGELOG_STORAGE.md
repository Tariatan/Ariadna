# Ariadna.Storage Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Versioning

- **Major** - behavior visible to other system components changes (breaking)
- **Minor** - new backward-compatible feature
- **Patch** - backward-compatible bug fix only

## [3.1.1] - 2026-10-25

### Fixed

- Add a backed-up, transactional Postapocalypse-to-Dystopian genre rename across the four genre tables, preserving catalog relationships.

## [3.1.0] - 2026-10-15

### Added

- Store XXX entries, VR and cast separately, with a three-actor save limit and transactional image saves. Initialize the additive schema-2 tables after recovery and a verified SQLite backup of existing catalogs; preserve existing tables and assets.

## [3.0.0] - 2026-10-11

### Changed

- Require catalog schema 2: person records reference shared numeric identities with optional unique TMDb IDs; Actor, Director, and Author no longer contain photo BLOBs.
- Read and save portraits as ID-named external PNG files using the existing recoverable image transaction. Preserve relationship IDs on unchanged selections and identify existing people by IDs when renaming.
- Provide an explicit one-time portrait reset against a verified schema-1 backup. Drop portrait data, compare all retained values and counters before commit, and compact/checkpoint the database afterwards.

## [2.0.3] - 2026-10-09

### Fixed

- Add explicit strict genre matching for WPF queries, while preserving legacy unknown-lookup behavior and people-search semantics.

## [2.0.2] - 2026-10-04

### Fixed

- Retain unchanged legacy genre/people relationships, including duplicate rows and their IDs, when saving other entry fields. Compare photo bytes before skipping unchanged people; explicit relationship edits retain their prior behavior.
- Honor configured game preview suffixes during recoverable image saves, validating filename characters before staging. Existing callers keep the `_preview` default.

## [2.0.1] - 2026-10-03

### Fixed

- Clear the read-only attribute on image recovery directories before cleanup, preventing an empty leftover save directory from blocking startup or subsequent saves. Preserve commit/rollback decisions and surface other access failures.

## [2.0.0] - 2026-10-03

### Changed

- Retargeted the storage library to .NET 10, raising the runtime requirement for consumers. Catalog schema, data format, and recovery behavior are unchanged.

## [1.0.0] - 2026-10-03

### Added

- Direct SQLite catalog operations, explicit schema and Unicode comparison, complete-entry transactions, integrity/backup operations, and recoverable external image writes.
