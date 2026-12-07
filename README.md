# OpenJam 1.2.1: 21:9 ultrawide

## Thank you, GTTeancum

OpenJam is an extraordinary piece of work. Bringing NBA JAM: On Fire Edition to PC as a native port is something
I had been waiting a very long time for, just to be able to enjoy this game again. You made that possible, with a
level of care that shows everywhere: the port itself, the mod manager, the video settings, the controller support.

Thank you for your time, your talent and for sharing it with everyone. This is my small way of giving something
back. Please take it, change it and use it however you like.

## What this is

An in-game **21:9 ULTRAWIDE** option. It widens the camera (more court on the sides) instead of stretching the 16:9
picture. It is **OFF by default**.

These are source patches only. No game files and no binaries are included.

## All changes

### Ultrawide

1. New **21:9 ULTRAWIDE** option in Options > Settings > Video. OFF by default, applies immediately, saved as
   `ultrawide` in `nbajam_ofe.toml`. Restore Defaults turns it off.
2. Wider 3D camera on the court, with no stretching.
3. The frame is presented at 21:9.
4. Aspect chosen per screen: videos, loading and VERSUS screens stay 16:9; logos, menus and matches use 21:9.
5. HUD and flat interface pieces keep their proportions.
6. On Fire flames on the player bars (orange and blue) stay centred on their bars.
7. Rim, ball and feet fire effects line up with the wider camera.

### Presentation (these apply with ultrawide ON and OFF)

8. Match intro: black, then curtains opening, starting on the game's own black glitch.
9. The screen stays black during boot until the EA video starts, so the boot logo no longer flashes.
10. Fullscreen start holds the first frame for 3 seconds, so the EA intro is no longer played while the window is
    still switching.

### Video settings

11. Output Resolution: added 2560x1080 and 3440x1440.
12. Fix: changing DISPLAY from FULLSCREEN to WINDOW no longer bounces back to fullscreen.
13. Output Resolution now resizes the window at once, without a restart.
14. The window never exceeds the usable area of the display, keeps its shape and is centred.
15. With a window size wider than 16:9, the game's own video mode is kept at 16:9.

### Build

16. Optional fix to build `src/watchdog.cpp` with Clang 23.

## Files

| File | Applies to |
|---|---|
| `openjam-1.2.1-ultrawide.patch` | the OpenJam 1.2.1 source tree |
| `0008-ultrawide-presenter.patch` | the ReXGlue SDK, on top of `tools/sdk-patches` 0001-0007 |
| `0009-fit-window-to-display.patch` | the ReXGlue SDK (windowed size, limited to the display) |
| `optional-clang23-watchdog.patch` | only needed to build with Clang 23 |

## How to apply

1. From the OpenJam root: `git apply openjam-1.2.1-ultrawide.patch`
2. Copy `0008-ultrawide-presenter.patch` and `0009-fit-window-to-display.patch` into `tools/sdk-patches/` (the SDK
   build scripts apply every patch there).
3. Rebuild the SDK, then the game, as in `BUILDING.md`.
4. In game: **Options > Settings > Video > 21:9 ULTRAWIDE**.

## Technical details

**`src/camera_probe.cpp` (new).** Overrides `sub_82510460`, the D3D flush of dirty shader constants
(r4 = dirty mask, r5 = first register, 0x4000 = vertex c0, r6 = shadow constants). Matching matrices get their
clip-space X scaled by (16/9)/(21/9) for the upload only; the guest copy is restored afterwards.

- Cameras: 16:9 view-projection matrices in either layout, including world-view-projection.
- Flat interface (orthographic, c0): narrowed while the frame is shown at 21:9.
- World particles: a separate 16:9 projection at c46.
- HUD particles: an orthographic projection at c46..c49; X scale and X position.
- `NbaCameraFrame()` picks the aspect per frame and times the match intro and the boot blackout.

**`src/frame_probe.cpp` (new).** Overrides `sub_8250C590` (the present path, calls `VdSwap`). Runs the logic above
once per frame and holds the first frame when starting fullscreen.

**`src/video_settings.cpp` / `.h`, `src/video_tab.cpp`, `src/nbajam_ofe_app.h`.** The `ultrawide` cvar, the menu row,
the extra resolutions, delayed DISPLAY and resolution switching (600 ms after the press, because the stall repeated
the held button) and the 16:9 video mode guard.

**`src/vp6_hooks.cpp`.** Calls `NbaVideoBlock()` so that videos are detected.

**`CMakeLists.txt`.** Adds the two new source files.

**SDK patch 0008.** `present_ultrawide` (present at 21:9), `present_ultrawide_sweep` (hold black, then open from the
centre), `present_boot_black` (keep the picture black during boot).

**SDK patch 0009.** `WindowSDL::SetWindowedSize` and fitting the window to the display.

## Timings (optional environment variables)

| Variable | Default (ms) | Meaning |
|---|---|---|
| `NBAJAM_SWEEP_DELAY_MS` | 570 | wait after the court camera appears |
| `NBAJAM_SWEEP_HOLD_MS` | 900 | black time |
| `NBAJAM_SWEEP_MS` | 550 | curtain opening time |
| `NBAJAM_INTRO_WAIT` | 3000 when fullscreen | first-frame hold at boot |

## Known limits

- **Vulkan only.** The intro and boot blackout are in the Vulkan presenter. D3D12 has not been tested.
- Tested on Windows 11, RTX 3060, a 3440x1440 display at 125% scaling. Other monitors, Linux and Steam Deck are
  untested.
- The ratio is fixed at 21:9.
- Screen detection is based on what each screen uploads, so modded front ends may need checking.

## Packaging and build notes

No packaging change: `tools/build_release.py` already takes the four files that differ (`nbajam_ofe.exe`,
`rexruntimerd.dll`, `rexgpu-xenosrd.dll`, `TracyClientrd.dll`).

Toolchain used: CMake 4.4.4, LLVM/Clang 23.1.7, Ninja, Visual Studio 2026, RelWithDebInfo. The SDK patches were
applied by hand with `git apply` because `tools/build_windows_sdk.ps1` fails on Windows PowerShell 5.1.
