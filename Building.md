# Building Odyssey Player 3D

## Toolchain

- Windows x64.
- Visual Studio 2026 with the *Desktop development with C++* workload (`CMakePresets.json` uses the `Visual Studio 18 2026` generator; edit the preset if you use another version).
- CMake 3.21+ and Git.
- **Immersity / LeiaSR SDK** (headers in `include\sr`, import libs in `lib`). Point `IMMERSITY_SDK_ROOT` at it.
- **LeiaSR Platform runtime** installed (`%ProgramFiles%\LeiaSR\Platform\bin`). Not required to compile, but the exe will not start without it.
- 7-Zip on `PATH` (used by the private-dependency bootstrap).
- For packaging: [NSIS](https://nsis.sourceforge.io/) and/or WiX 4.

## Clone and dependencies

```powershell
git clone --recurse-submodules https://github.com/RossGraeber/odyssey-player-3d.git
cd odyssey-player-3d
.\third_party\vcpkg\bootstrap-vcpkg.bat -disableMetrics
.\third_party\vcpkg\vcpkg.exe install `
  --triplet x64-windows `
  --x-manifest-root=. `
  --x-install-root=.\vcpkg_installed
.\tools\bootstrap-private-deps.ps1
```

`bootstrap-private-deps.ps1` downloads LAV Filters 0.83 (and the Intel MFX plugin), verifies their SHA-256 and stages them under `build\mvc_probe\deps\lav-0.83` for the MVC/ISO path. It never registers filters or touches the registry.

## Configure, build, test

```powershell
$env:IMMERSITY_SDK_ROOT = 'D:\path\to\LeiaSR-SDK'
cmake --preset windows-debug
cmake --build --preset windows-debug
ctest --preset windows-debug --output-on-failure --interactive-debug-mode 1
```

Output: `build\windows-debug\Debug\odyssey.exe`. Use `windows-release` for an optimised build (`build\windows-release\Release\odyssey.exe`).

Tests that present a real window need a visible, interactive desktop; do not run them from a service session. The full-file playback smoke is skipped unless `ODYSSEY_TEST_M2_FSBS_MKV` points at a Full-SBS MKV:

```powershell
$env:ODYSSEY_TEST_M2_FSBS_MKV = 'H:\3D\some-full-sbs.mkv'
ctest --preset windows-debug -R odyssey-m2 --output-on-failure --interactive-debug-mode 1
```

Manual UI scenarios live in `tests/ui/scenarios/*.md`; see `tests/ui/README.md`.

## Command-line modes

```text
odyssey.exe [--smoke-test] [--spike <path>] [--spike-smoke <path>]
            [--play <path>] [--play-smoke [path]] [--player-smoke <path> [seconds]]
```

No arguments = interactive player.

## Packaging the installer

Only the Release preset is packageable (the Debug CRT is not redistributable).

NSIS (the artifact published on Releases):

```powershell
cmake --preset windows-release
cmake --build --preset windows-release
cpack -G NSIS -C Release --config build/windows-release/CPackConfig.cmake
```

Produces `Odyssey Player 3D-<version>-win64.exe` in the repo root. It bundles `odyssey.exe`, the FFmpeg DLLs and the VC++ CRT. The LeiaSR runtime DLLs are deliberately **not** bundled; they are delay-loaded from the installed Platform.

WiX MSI (optional):

```powershell
dotnet tool install wix --tool-path .dotnet-tools               # once
.dotnet-tools\wix.exe extension add WixToolset.UI.wixext -g    # once
$env:PATH = "$PWD\.dotnet-tools;$env:PATH"
cpack -G WIX -C Release --config build/windows-release/CPackConfig.cmake
```

## Cutting a release

1. Bump `project(... VERSION x.y.z)` in `CMakeLists.txt` and commit.
2. Build the NSIS installer as above.
3. Publish:

```powershell
gh release create vX.Y.Z "Odyssey Player 3D-X.Y.Z-win64.exe" --title "Odyssey Player 3D X.Y.Z" --generate-notes
```

## Source map

| Path | Contents |
| --- | --- |
| `src/main.cpp` | Entry point, command-line modes |
| `src/app/AppShell.cpp` | App state, media lifecycle, SR eligibility |
| `src/app/Win32Window.cpp` | Native window and input |
| `src/app/D3D11Device.cpp`, `StereoCompositor.cpp`, `StereoLayout.cpp` | Rendering, per-eye composition |
| `src/app/ImmersityWeaver.cpp` | SR runtime loading and weaving |
| `src/app/VideoPipeline.cpp`, `AudioOutput.cpp`, `MvcPipeline.cpp` | FFmpeg decode, WASAPI audio, ISO/MVC path |
| `tests/` | Unit and smoke tests |
| `tools/mvc_probe/` | Standalone DirectShow MVC feasibility probe |
| `docs/wiki.md` | Internal architecture runbook |
