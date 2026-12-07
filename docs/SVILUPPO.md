# Building and development

## Building

Requirements: Visual Studio Build Tools 2022 (C++ x64, including CMake and Ninja), Windows 10/11
SDK and Git. Python with Pillow is only needed to regenerate the icons from the SVG drawings in
`resources/logo` (`python scripts/make_icon.py`, verify with `--check`).

```powershell
.\scripts\fetch-deps.ps1
```

```powershell
.\scripts\build.ps1
```

```powershell
.\build\Release\bin\felidesk_tests.exe
```

The tests open a window with moving shapes in the top left corner for the video checks; `--quiet`
hides it. `--filter congestion --net` measures delay over simulated narrow lines.

```powershell
.\scripts\package.ps1
```

Packages are written to `dist\`.

## Project layout

| Folder | Content |
|---|---|
| `src/core` | utilities, settings, log, images |
| `src/crypto` | identity, signatures, DPAPI, J-PAKE |
| `src/net` | signalling, rendezvous server, WebRTC connection |
| `src/session` | engine, incoming and outgoing sessions, protocol |
| `src/video` | capture, GPU conversion, encoding, decoding, rate control |
| `src/audio` | WASAPI and Opus |
| `src/input` | mouse, keyboard, clipboard |
| `src/files` | file transfer and shared folder |
| `src/update` | signed updates from GitHub releases |
| `src/ui` | Direct2D interface |
| `src/app`, `server`, `installer`, `tools`, `tests` | executables |

The engine (`fd_core`) does not depend on the interface and is tested without windows.

```
Viewer                              Rendezvous server                          Controlled PC
  |  signed messages  ------------------>  relayed  ------------------>  signature check, request
  |<====================== encrypted WebRTC (direct, or TURN relay) ===========================>|
  |  channels: control · video · audio · input · file · motion                                  |
```

## Command line

`FeliDesk.exe --data-dir <folder>` uses a separate profile (handy to test two instances).
`--minimized` starts in the notification area.
