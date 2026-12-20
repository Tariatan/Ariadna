# Ariadna

Ariadna is a personal Windows media catalog built with .NET 10 WPF and SQLite. WPF is the sole supported desktop application.

## Features

- Five permanent tabs in order: Movies, Games, Library, Documentaries and XXX.
- Poster browsing, collection-specific filters and retained tab state.
- Native metadata editors and shared person portraits.
- TMDb metadata lookup, MediaInfo inspection, discovery and ignored paths.
- Configured media player and file-manager integration.

![Ariadna poster grid](docs/view.png)

## Requirements and configuration

Windows 10+ (x64) and .NET 10 are required for framework-dependent runs. Development uses SDK 10.0.401 or a newer 10.0.4xx patch as selected by `global.json`. Preview SDKs are excluded. A self-contained publish includes the runtime.

Configure the existing SQLite catalog, image folders, media roots, external tools and TMDb API key in `Ariadna/App.config`. See [SQLite operations](docs/SQLITE-OPERATIONS.md) for disposable overrides and matched database/image recovery.

## Build, test and publish

Dependencies use checked-in NuGet lock files.

```powershell
dotnet restore Ariadna.slnx --locked-mode
dotnet build Ariadna.slnx -c Release --no-restore
dotnet test Ariadna.slnx -c Release --no-build --no-restore
dotnet publish Ariadna/Ariadna.csproj -c Release -r win-x64 --self-contained true --no-restore -o publish
```

Automated tests run headlessly. WPF layout checks use detached visual trees on an STA dispatcher. Check native mouse and keyboard interaction separately on Windows in each affected mode.

Run `Ariadna.exe`. A second launch activates the existing instance. Ctrl+Tab / Ctrl+Shift+Tab cycle tabs. Ctrl+1 through Ctrl+5 select them directly in the order above. Switching waits for an open modal editor to close.

## Documentation

- [Design decisions](docs/DECISIONS.md) explain the architectural trade-offs.
- [SQLite operations](docs/SQLITE-OPERATIONS.md) covers storage, configuration and recovery.
- [Ariadna changelog](CHANGELOG_ARIADNA.md) covers desktop application releases.
- [Storage changelog](CHANGELOG_STORAGE.md) covers all Ariadna.Storage releases.
- [Plan](docs/PLAN.md) contains user-maintained upcoming work.
- [Agent instructions](AGENTS.md) define engineering and verification rules.
