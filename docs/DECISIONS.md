# Design Decisions

## D001. Keep direct SQLite access behind a storage boundary

Ariadna uses direct SQLite commands in Ariadna.Storage. The original LocalDB and EF6 implementation required a database server, generated models and persistence logic distributed across the desktop application. The catalog fits a local database. Explicit storage operations remove those deployment dependencies and allow provider-level testing independently of the UI.

Storage owns SQL, mapping, validation and complete-entry transactions. This requires explicit query and comparison semantics. SQLite's built-in case handling cannot preserve the required Unicode searches, and SQL wildcard matching would change literal searches. Ariadna supplies its own comparison and search functions and accepts differences in ordering from the former SQL Server collation.

## D002. Preserve catalog identities and unchanged relationships

Existing catalogs can contain duplicate paths, duplicate relationship rows, nullable values and identity counters above the highest remaining ID. External images also depend on existing entry IDs. Reassigning IDs, enforcing path uniqueness or normalizing existing relationships during unrelated edits can destroy information or associate images with the wrong entries.

Preserve original IDs, identity high-water marks, nullable values and unchanged relationship rows, including their individual IDs. Explicit relationship edits may replace the affected selection, including clearing it. Treat cleanup and deduplication as separate changes requiring their own acceptance.

## D003. Recover external images and catalog changes as one dataset

Ariadna retains external ID-based image files. SQLite transactions cannot roll back filesystem changes. Saving metadata and replacing images independently could leave a valid database referring to the wrong images after a failure.

Stage image replacements with durable previous copies and a recovery journal. Promote the images before committing the database transaction and use its commit token to resolve interrupted saves. This adds recovery work and allows independent readers to briefly observe promoted images before commit. Backup and restore must preserve the database and matching assets together.

## D004. Share person identities across roles and collections

A person can appear in several roles and collections. Names can change, and different people can share a name. Role-specific portrait storage duplicated images and made reuse across roles difficult.

Keep role relationships separate while linking them to a shared local person identity with an optional unique TMDb ID. Store the portrait under that local identity. A portrait change affects every reference to the same person. Removing an entry must preserve shared people and their portraits. Missing portraits are valid and can be supplied later.

## D005. Use WPF for customizable, high-performance poster browsing

The custom WinForms image list had become difficult to maintain. WPF offered richer control over the appearance and behavior of the interface. Its virtualized list can recycle poster rows as the user scrolls, keeping browsing responsive without creating a control for every catalog entry.

Rebuilding the desktop interface in WPF let us retire the custom image list and its maintenance burden. Keep poster browsing virtualized when changing the layout or styling.
