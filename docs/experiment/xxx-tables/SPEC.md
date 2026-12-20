# Should XXX keep separate entry and cast tables?

Provisional investigation. No schema change is approved.

## What the original design solved

The design revision that introduced XXX on 2026-10-15 explicitly tied the additive schema-2 tables to compatibility with the four-collection WinForms application. That application could continue reading its existing tables without seeing XXX entries. [Ariadna 5.0.0](../../../CHANGELOG_ARIADNA.md) retired WinForms on 2026-11-02. The original compatibility constraint has expired.

[The XXX schema](../../../Ariadna.Storage/XxxSchema.sql) gives entries and cast relationships their own IDs while reusing Actor records. Movies and XXX can therefore have the same numeric entry ID and different posters. XXX supports VR, up to three cast members and one screenshot. It omits movie genres and directors.

## Question

Does separate storage still prevent concrete errors or simplify maintenance enough to justify the extra schema and collection-specific queries?

## Investigation

- Compare the current layout with a shared movie table and cast table keyed by collection and entry identity. Identify which query, save, delete, upgrade and recovery paths each design would simplify or complicate.
- Trace two synthetic entries with the same numeric ID in different collections and one shared actor. Account for filtering, editing, deleting one entry, restoring both image sets and keeping the shared portrait.
- Check [storage upgrade tests](../../../Ariadna.Storage.Tests/XxxStorageTests.cs) and [XXX workflow tests](../../../Ariadna.Tests/XxxCatalogTests.cs). Identify any gaps in coverage for older schema-2 catalogs, overlapping IDs and collection isolation.

## Decision criteria

The investigation is complete when it distinguishes the original compatibility reason from current requirements, demonstrates the outcome of the overlapping-ID case for each option and identifies any migration and rollback costs. Recommend retaining separate tables if consolidation offers no concrete maintenance benefit or requires breaking existing identities.

Reject any alternative that mixes collection results, loses relationship IDs, changes image ownership or prevents matched recovery. Record a permanent decision only after explicit acceptance.
