# Contributing to FolderScope

Thanks for helping improve FolderScope. By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Report a bug or suggest a feature

Open an issue on GitHub:

- **Bug:** use the bug report form. Include the FolderScope version, Windows version, steps to reproduce, expected and actual behavior, and logs or screenshots if you have them.
- **Feature:** use the feature request form. Describe the problem and the change you want.

Search existing issues first so the same report is not filed twice.

Do not open a public issue for a security problem. Follow [SECURITY.md](SECURITY.md) instead.

## Development setup

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). `global.json` asks for the 8.0 SDK and rolls forward to the latest 8.0 feature band.

FolderScope is a Windows 10/11 x64 WinForms app. The scanner and tests target plain `net8.0`, so you can build and test on Windows, Linux, or macOS. Running the UI requires Windows (or a Windows VM) with the .NET 8 desktop runtime for a debug build.

### Tests

```bash
dotnet test tests/FolderScope.Core.Tests -c Release
```

### Run from source (Windows)

```powershell
dotnet run --project src\FolderScope.App -c Debug
```

### Publish the self-contained exe

On Windows:

```powershell
.\build\publish-win-x64.ps1
.\artifacts\win-x64\FolderScope.exe
```

On Linux or macOS:

```bash
./build/publish-win-x64.sh
```

The publish scripts run the tests, then write `artifacts/win-x64/FolderScope.exe`. GitHub Actions and GitLab CI both call `build/publish-win-x64.sh`.

See [README.md](README.md) for more build and run details.

## Pull request workflow

1. Fork the repository and clone your fork.
2. Create a branch from `main` for your change.
3. Make the change. Keep scanner logic in `src/FolderScope.Core` and UI code in `src/FolderScope.App`.
4. Run `dotnet test tests/FolderScope.Core.Tests -c Release` and confirm it passes.
5. Push the branch to your fork and open a pull request against `main`.
6. Fill in the pull request template: summary, related issue, type of change, and testing done.

## Coding style

- Match the existing C# in the file you are editing: file-scoped namespaces, nullable reference types, and implicit usings.
- `Directory.Build.props` enables nullable, latest language version, and treats warnings as errors. A change that introduces a warning will fail the build.
- Core tests use xUnit. Prefer a focused test when you change scan totals, date filters, path handling, or file transfer behavior.
- Keep the published output a single self-contained `FolderScope.exe`.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). Report unacceptable behavior as described there.
