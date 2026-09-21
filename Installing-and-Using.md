# Installing and Using Odyssey Player 3D

## Requirements

- Windows 10/11 x64.
- An Immersity / LeiaSR display (Samsung Odyssey G90XF or other supported panel) for 3D output. Without one the player still runs in 2D.
- **LeiaSR Platform runtime installed.** Odyssey does not ship the SR runtime; it loads `SimulatedReality*.dll` and `opencv_world343.dll` from `%ProgramFiles%\LeiaSR\Platform\bin` (or the directory named by `ODYSSEY_IMMERSITY_RUNTIME_DIR`). Get it from your display vendor:
  - **Samsung Odyssey 3D (G90XF):** install [Samsung Odyssey 3D Hub](https://apps.microsoft.com/detail/xp8lx6slrzb813) from the Microsoft Store. It installs the LeiaSR runtime and SR Service (a standalone copy of the runtime installer is left in `C:\Program Files\Odyssey 3D Hub\InstallerFiles`).
  - **Acer SpatialLabs:** the runtime ships with [SpatialLabs Experience Center](https://www.acer.com/us-en/spatiallabs).
  - **Other / developers:** [Immersity developer portal](https://immersity.ai/developers) → [SDK portal](https://support.immersity.ai/sdk) (account required).
- The Visual C++ runtime is bundled in the installer; nothing else to install.

## Install

1. Download `Odyssey Player 3D-<version>-win64.exe` from the [Releases page](https://github.com/RossGraeber/odyssey-player-3d/releases).
2. Run it. The installer places `odyssey.exe`, the FFmpeg DLLs and the Visual C++ runtime in `C:\Program Files\Odyssey Player 3D` and adds a Start-menu shortcut.
3. Launch **Odyssey Player 3D** from the Start menu.

Uninstall from *Settings > Apps* or with `Uninstall.exe` in the install folder.

## Opening media

Any of:

- Press **O** or click **Open** in the control strip (native file picker).
- Drag a file onto the window.
- Command line: `odyssey.exe --play "D:\3D\movie.mkv"` (also works for `.iso`).

Supported media:

| Type | Notes |
| --- | --- |
| Full-SBS / Half-SBS MKV, MP4 | Layout auto-detected from frame size; override with **L** |
| Blu-ray MVC ISO | Attached read-only; pick the title with **I** if the auto-selected playlist is wrong |
| Subtitles | External UTF-8 `.srt` next to the file, embedded SubRip, Blu-ray PGS |

Not supported: ASS/SSA, WebVTT, non-PGS bitmap subtitles, Blu-ray menus / BD-J.

## Controls

The bottom control strip has Open, Play/Pause, Stop, scrubber, Volume/Mute, Audio, Captions, Layout, Swap Eyes, Fullscreen and Close. It and the cursor auto-hide during playback and return on mouse movement. Hovering a control shows its description and shortcut.

| Action | Shortcut |
| --- | --- |
| Play/pause | Space / K |
| Stop | S |
| Seek 5 s (Shift 30 s, Ctrl 60 s) | Left / Right |
| Restart | Home |
| Volume 5% | Up / Down or mouse wheel |
| Mute | M |
| Fullscreen | F / F11 / Alt+Enter / double-click |
| Leave fullscreen, or quit when windowed | Esc |
| Quit | Ctrl+Q |
| Open | O |
| Audio track | A |
| Captions menu (shortcut reserved) | C |
| Layout (Auto / Full-SBS / Half-SBS / 2D) | L |
| Swap eyes | E |
| Blu-ray title | I |

## Getting 3D output

Stereo weaving is enabled only when all of these hold:

- The LeiaSR runtime is loaded and its service is running.
- The window is fullscreen on the 3D monitor.
- The window is in the foreground and has focus.

Otherwise the player shows a normal 2D image. Press **F** to go fullscreen on the 3D display and click the window if it lost focus. If depth looks inverted, press **E** to swap eyes.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Launch fails with a missing `SimulatedReality*.dll` | Install the LeiaSR runtime ([Samsung Odyssey 3D Hub](https://apps.microsoft.com/detail/xp8lx6slrzb813) on a G90XF), or set `ODYSSEY_IMMERSITY_RUNTIME_DIR` to its `bin` folder |
| Always 2D | Check the SR service is running, the window is fullscreen on the 3D panel, and it has focus |
| ISO opens but the wrong movie / bonus content plays | Press **I** and choose another title |
| No subtitles | Only SRT (UTF-8), embedded SubRip and PGS are read; check the Captions menu is not Off |
| No audio / wrong language | Press **A** and pick another track |
