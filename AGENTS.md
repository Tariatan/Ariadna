# Ariadna Development Instructions

## Safety boundaries

- Preserve catalog IDs, metadata, relationships, ignore entries and external images. Preserve unchanged legacy relationship rows, including duplicates and their IDs.
- Treat the database and external images as one matched dataset. Read [SQLite operations](docs/SQLITE-OPERATIONS.md) before changing persistence, image handling, backup or recovery.
- Use synthetic data and disposable directories for write tests. Keep credentials and personal catalog contents out of examples, diagnostics and generated documentation.
- [PLAN.md](docs/PLAN.md) belongs exclusively to the user. Never edit it, including task status, completion notes or formatting.

## Architecture

- `Ariadna` is the sole desktop application. It uses .NET 10 WPF with one application instance and five permanent tabs (Movies, Games, Library, Documentaries and XXX).
- Keep collection-specific workflows and presentation in `Ariadna`. Keep SQL, mapping, transactions and recoverable image saves in `Ariadna.Storage`.
- Preserve ID-based image filenames, configured preview suffixes and shared person identities.

## Development and verification

- Use [README.md](README.md) for setup, build, test, run and publish instructions. Close running Ariadna instances before rebuilding.
- Work in independently usable slices. Protect existing behavior with characterization tests before broader refactoring.
- Run `dotnet restore Ariadna.slnx --locked-mode`, then `dotnet build Ariadna.slnx -c Release --no-restore` and `dotnet test Ariadna.slnx -c Release --no-build --no-restore`.
- Keep all automated tests headless. Never show or activate windows, open native popups or dialogs, or access the desktop clipboard.
- Use detached STA visual trees and model/action contracts in `Ariadna.Tests`. Verify UI changes separately with native Windows mouse and keyboard checks in the affected modes.
- Use real SQLite provider tests in `Ariadna.Storage.Tests` for query, transaction and recovery behavior.
- Report checks actually performed and distinguish verified behavior, remaining work and blocked checks.

## Versioning

- Bump each project whose implementation changes. Whenever any project version changes, also bump `Ariadna`. Leave other unchanged projects at their existing versions.
- Use Major for breaking changes, Minor for compatible features and Patch for compatible fixes.
- Keep all changelogs in the repository root. Record notable changes to `Ariadna` in [CHANGELOG_ARIADNA.md](CHANGELOG_ARIADNA.md) and `Ariadna.Storage` in [CHANGELOG_STORAGE.md](CHANGELOG_STORAGE.md). Test projects need no changelogs.
- Keep dated releases newest first and aligned with project versions. Follow `check-changelog-versioning` for categories and release checks.

## Project documentation

- Read relevant [design decisions](docs/DECISIONS.md) before changing established behavior or architecture. Use `record-decision` for confirmed, non-obvious trade-offs that are costly to reverse. Preserve decision IDs and mark superseded choices.
- Use `grill-with-docs` for requested design interviews and `domain-modeling` for ambiguous terminology. Create `docs/GLOSSARY.md` only on explicit request.
- For optional local investigations, use `to-spec` to capture the question, acceptance criteria and rejection criteria in `docs/experiment/<idea>/SPEC.md`.
- Use `to-tickets` when independently verifiable slices and dependencies justify a sibling `TICKETS.md`.
- Experiments remain provisional until explicit acceptance. Preserve significant accepted decisions in the decision log. Retire only the reviewed experiment after preserving evidence, resolving open work and checking references.
- Keep documentation links repository-relative. Refer to shared context primitives by name. Remove trailing empty lines from edited files.
