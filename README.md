# Leading Edge — Go port

[![Latest release](https://img.shields.io/github/v/release/chrplr/leadingedge-go)](https://github.com/chrplr/leadingedge-go/releases/latest)

**▶ Play it in your browser: <https://chrplr.github.io/leadingedge-go/>**

A Go re-implementation of the Pygame Zero game **Leading Edge** from *Code the Classics
Volume 2* (Raspberry Pi Press), built on
[go-sdl3](https://github.com/Zyko0/go-sdl3) and the
[pgzgo](https://github.com/chrplr/pgzgo) harness.

All images, sounds and music are embedded, so `go build` produces a single
self-contained binary that needs no asset files at run time.

## Controls

Racing game.

| Action | Keyboard | Gamepad |
|--------|----------|---------|
| Steer  | Left / Right | D-pad, or left stick (proportional) |
| Accelerate | Ctrl, Z, Space, or Enter | A |
| Brake  | Shift or X | B |
| Start  | any Accelerate key | A |
| End race | Esc | — |

Gamepad support is native-only; the in-browser build is keyboard-only.

**Playing on a non-US keyboard?** The game reads *physical key positions* (US QWERTY layout), not the printed letters — so on an AZERTY or QWERTZ keyboard a labelled key may sit somewhere else. Find each key on the picture below and press the same spot on your own board.

![Keyboard controls for Leading Edge](keyboard.svg)

## How to play

**The goal.** It's an arcade racer. Drive **5 laps** of the circuit as fast as you can while a pack of computer-controlled cars gets in your way. When you cross the line on the final lap the race ends and your times are shown.

**Driving.** **Steer** left/right, hold **accelerate** to build speed, and tap the **brake** going into the tighter bends so you don't run wide. Drifting off the edge of the track or clipping a rival scrubs your speed, so smooth lines are faster than flat-out.

**Times.** The game clocks every lap and highlights your **fastest lap** — beating your own best is the real challenge. Press **Esc** to end the race early.

## Download

Prebuilt, self-contained binaries — no install, no dependencies, assets embedded.
Grab the latest for your platform:

- **Linux** (amd64) — [leadingedge-linux-amd64.tar.gz](https://github.com/chrplr/leadingedge-go/releases/latest/download/leadingedge-linux-amd64.tar.gz)
- **macOS** (Apple Silicon) — [leadingedge-macos-arm64.tar.gz](https://github.com/chrplr/leadingedge-go/releases/latest/download/leadingedge-macos-arm64.tar.gz)
- **Windows** (amd64) — [leadingedge-windows-amd64.zip](https://github.com/chrplr/leadingedge-go/releases/latest/download/leadingedge-windows-amd64.zip)

All versions are on the [releases page](https://github.com/chrplr/leadingedge-go/releases).

## Run

```sh
go run .
```

go-sdl3 bundles the SDL3, SDL3_image and SDL3_mixer libraries and extracts them at
startup, so no system SDL install is needed.

## Headless self-test

```sh
go run . -selftest   # steps the game logic without a window, then exits
```

## Provenance & license

Ported to Go from the Python original in *Code the Classics Volume 2*. The game
design and original assets are © their respective authors / Raspberry Pi Press.

The original Python code and assets are in Raspberry Pi Press's [Code the Classics — Volume 2](https://github.com/raspberrypipress/Code-the-Classics-Vol2) repository.

Copyright (C) 2026 Christophe Pallier.

The Go source code of this port is licensed under the [Apache License, Version 2.0](LICENSE)
(`SPDX-License-Identifier: Apache-2.0`). That licence covers the Go source only —
the game design and original assets remain © their respective authors /
Raspberry Pi Press.

See `Python_and_Go_implementation_comparison.md` for a walkthrough of how the port
maps onto the original.
