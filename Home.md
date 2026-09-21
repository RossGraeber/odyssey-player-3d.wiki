# Odyssey Player 3D

Odyssey is a native Windows 3D movie player for Side-by-Side (SBS) video files and Blu-ray MVC ISO images on Immersity / LeiaSR glasses-free 3D displays (tuned for the Samsung Odyssey G90XF).

- **Users:** [Installing and Using](Installing-and-Using) — download the installer, set up the LeiaSR runtime, play media, shortcuts, troubleshooting.
- **Developers:** [Building](Building) — toolchain, dependencies, build, tests, packaging, and cutting a release.

## What it does

- Plays Full-SBS and Half-SBS MKV/MP4 files.
- Opens Blu-ray MVC ISO images directly (read-only) with title selection.
- Audio through WASAPI shared mode, with track switching, volume and mute.
- Captions: external UTF-8 SRT, embedded SubRip, Blu-ray PGS.
- Native fullscreen stereo output through the Immersity weaver, with automatic 2D fallback when stereo conditions are not met.

## Links

- Source: https://github.com/RossGraeber/odyssey-player-3d
- Releases: https://github.com/RossGraeber/odyssey-player-3d/releases
- Internal architecture notes: [docs/wiki.md](https://github.com/RossGraeber/odyssey-player-3d/blob/main/docs/wiki.md)
