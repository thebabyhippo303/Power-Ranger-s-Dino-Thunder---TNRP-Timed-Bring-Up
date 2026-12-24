<div align="center">

<img src="launcher/icon.png" alt="Power Rangers: Dino Thunder emblem" width="128">

# Power Rangers: Dino Thunder

**Native static recompilation of *Power Rangers: Dino Thunder* (GameCube, USA · `GRUE78`) for Linux x86-64, Windows x64, and Android arm64**

[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](LICENSE)
[![Release: v0.1.1](https://img.shields.io/badge/Release-v0.1.1%20(Linux%20%2B%20Windows%20%2B%20Android)-brightgreen)](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp/releases/tag/v0.1.1)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86--64%20%7C%20Windows%20x64%20%7C%20Android%20arm64-2f81f7.svg)](#quick-start)
[![Host: Kami-No-Shinden](https://img.shields.io/badge/host-Kami--No--Shinden%205edcd97-8957e5.svg)](https://github.com/thebabyhippo303/Kami-No-Shinden)
[![Lifter: Nimbus Lifter](https://img.shields.io/badge/lifter-Nimbus%20Lifter%203afce85-d29922.svg)](https://github.com/thebabyhippo303/Nimbus-Lifter)
[![Renderer: Eye of Providence](https://img.shields.io/badge/renderer-Eye%20of%20Providence%20v0.1.21-0e8a16.svg)](https://github.com/thebabyhippo303/eye-of-providence)
[![Visit nimbusrecomp.org](https://img.shields.io/badge/web-nimbusrecomp.org-ff69b4.svg)](https://nimbusrecomp.org)

</div>

---

> **Playability Status:** Mostly playable according to DecompBuddy standards. A finished playthrough has not been completed yet.

## Built with Recomp Die Press

This standalone release was produced with **Recomp Die Press**, TNRP's streamlined single-file port packaging system for **Linux x86-64 (`.run`)**, **Windows x64 (`.exe`)**, and **Android arm64 (`.apk`)**.

- **More efficient & lightweight:** each game ships as one self-contained standalone launcher instead of a full multi-console hub, with direct intake for `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` discs.
- **Pre-built Aurora shader warmup:** ships with a verified initial Aurora shader pipeline table (`initial_pipeline_cache.db`, **80 pipelines**) precompiled at startup so shaders warm up before gameplay begins, while any unseen shaders still compile seamlessly on demand.
- **Same-day upgrades across every port:** because every Recomp Die Press title shares the same pipeline, once shader tooling or any new host, renderer, or launcher feature is integrated, **all Recomp Die Press ports can be re-pressed in a single day** so every game receives the update together.

**Ports built with Recomp Die Press:**
[Beyblade VForce: Super Tournament Battle](https://github.com/thebabyhippo303/BeyBlade-VForce-GameCube-Recomp) (`GBTE70`) · [Darkened Skye](https://github.com/thebabyhippo303/Darkened-Sky-Recomp-Bring-Up) (`GDQE7L`) · [Finding Nemo](https://github.com/thebabyhippo303/Finding-Nemo-Recomp-Bringup) (`GNEE78`) · [Disney-Pixar Cars](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup) (`GKJE78`) · [Hello Kitty Roller Rescue](https://github.com/thebabyhippo303/Hello-Kitty-Roller-Rescue-GC-Recomp) (`GH6EAF`) · [TMNT 3: Mutant Nightmare](https://github.com/thebabyhippo303/TMNT3-GC-RECOMP) (`G3QEA4`) · [Samurai Jack: The Shadow of Aku](https://github.com/thebabyhippo303/Samurai-Jack-The-Shadow-of-Aku-GC-Recomp) (`GJCE8P`) · [BIONICLE Heroes](https://github.com/thebabyhippo303/Bionicle-heros-recomp) (`GVHE4F`) · [Power Rangers: Dino Thunder](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp) (`GRUE78`) · [BIONICLE](https://github.com/thebabyhippo303/Bionicle-GC-Recomp) (`GVOE69`) · [Teenage Mutant Ninja Turtles (2003)](https://github.com/thebabyhippo303/TMNT-GC-RECOMP) (`GTFEA4`) · [Battalion Wars](https://github.com/thebabyhippo303/Batallion-Wars-recomp) (`G8WE01`) · [Army Men: RTS](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-) (`GARE5H`) · [Dragon Ball Z: Sagas, Budokai & Budokai 2](https://github.com/thebabyhippo303/SAGAS-BK-BK2-RECOMP-Rebuilt-on-the-new-Dev-Stack-to-feed-the-other-ports-made-with-it-) (`GZEE70`/`GD7E70`/`GZ3E70`) · **[TNRP GameCube Vault](https://github.com/thebabyhippo303/TNRP-GameCube-Vault)** (all 16 games in one package)

---

A native static-recompilation port of **Power Rangers: Dino Thunder** (GameCube, USA, `GRUE78`) built with the TNRP method and part of **[nimbusrecomp.org](https://nimbusrecomp.org)**: the game's PowerPC code is translated ahead of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)**) and compiled natively for your system. A clean GPL-3.0 host (**[Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden)**) supplies guest RAM, Flipper device registers, timing and interrupts, controllers, memory card, disc I/O, and audio mixing, while **[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) (EoP)** renders graphics directly over Vulkan. There is no emulator and no interpreter anywhere in this project, and no fallback path.

> **No game code or assets are in this repository or in any release.** You must supply your own legally dumped disc of the USA release (`GRUE78`). The launcher checks the game ID and `main.dol` SHA-256 (`06f94eea…3fe9`) before launching.

[Quick Start](#quick-start) · [What's in v0.1.1](#whats-in-v011) · [Gameplay](#gameplay) · [Controls & Hotkeys](#controls--hotkeys) · [Building from Source](#building-from-source) · [License & Provenance](#license--provenance)

---

## Quick Start

### Prebuilt Launchers ([`v0.1.1` on Releases](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp/releases/tag/v0.1.1))

Download the standalone launcher for your platform, open it, pick your legally dumped USA `GRUE78` disc, and press **Play** — no coding or build toolchain required.

| Platform | Download (`v0.1.1`) | Size | How to run |
| :--- | :--- | ---: | :--- |
| **Linux x86-64** | [`power-rangers-dino-thunder-grue78-linux-x86_64.run`](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp/releases/download/v0.1.1/power-rangers-dino-thunder-grue78-linux-x86_64.run) | 122.7 MiB | `chmod +x power-rangers-dino-thunder-grue78-linux-x86_64.run && ./power-rangers-dino-thunder-grue78-linux-x86_64.run` |
| **Windows x64** | [`power-rangers-dino-thunder-grue78-windows-x86_64.exe`](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp/releases/download/v0.1.1/power-rangers-dino-thunder-grue78-windows-x86_64.exe) | 102.7 MiB | Double-click to launch |
| **Android arm64** | [`power-rangers-dino-thunder-grue78-android-arm64.apk`](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp/releases/download/v0.1.1/power-rangers-dino-thunder-grue78-android-arm64.apk) | 105.7 MiB | Install APK, choose your disc, and tap **Play** |
| **Checksums** | [`SHA256SUMS`](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp/releases/download/v0.1.1/SHA256SUMS) | — | Verify download integrity |

**Supported disc formats:** `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` (including multi-part `.rar` archives on desktop).

---

## What's in `v0.1.1`

- **Three platforms out of the box:** standalone launchers for **Linux x86-64**, **Windows x64**, and **Android arm64**.
- **Measured performance:** **200+ FPS** uncapped on Intel integrated Arc graphics (Linux laptop).
- **Vulkan rendering (1×–6×) on Eye of Providence `v0.1.21`:** includes the `v0.1.19` high-resolution wipe fix eliminating the 5× projected shadow-quad border seam around the Tyranno Zord, plus configurable internal resolution scaling, VSync, fullscreen, performance overlay (`F3`), and in-game menu (`F1`).
- **Controller upgrades (Eye of Providence `v0.1.18+`):** Full-range smooth radial sticks, per-axis stick inversion and stick swap, 1–10 C-stick sensitivity, fixed controller rebinding, and a live dual-stick monitor in `F1 -> Controls`.
- **Saves, save states & HD texture packs:** Memory card saves, full-state save/load (`F5` / `F7` and `F1` menu), and custom HD texture pack support.
- **Broad disc intake:** Reads uncompressed, compressed, and archived GameCube disc images directly without manual unpacking.

### Release Stack (`v0.1.1`)

| Component | Source | Revision |
| :--- | :--- | :--- |
| Host | [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden) | `main @ 5edcd97` |
| Renderer | [Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) | `v0.1.21` |
| Translator | [Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter) | `main @ 5edcd97` |

---

## Gameplay

| | |
|---|---|
| ![The intro movie: the Rangers, decoded by the game's own Bink player](docs/screenshots/intro.png) | ![The title screen: Press START](docs/screenshots/title.png) |
| ![The prompt: "Are you ready to start Mission 1?"](docs/screenshots/mission-1.png) | ![The Tyranno Zord in Reefside at night](docs/screenshots/reefside.png) |
| ![The briefing: "Mesogog's forces will be looking for us, so we'll have to move fast."](docs/screenshots/mesogog.png) | ![A Power Cell's beam of light ahead of the Zord](docs/screenshots/power-cell-beam.png) |
| ![The goal: "Grab all of the Power Cells."](docs/screenshots/power-cells.png) | ![A Power Cell taken: "Great! Tyranno's power levels have increased."](docs/screenshots/power-up.png) |

See [`docs/STATUS.md`](docs/STATUS.md) for the bring-up log and technical notes.

---

## Controls & Hotkeys

GameCube controllers and standard gamepads work out of the box (rebindable in `F1 -> Controls`).

| Key | Action |
| :--- | :--- |
| `F1` | Renderer menu (picture, scaling, performance, controls, save states) |
| `F3` | Performance overlay |
| `F5` / `F7` | Save state / load newest state |
| `F11` | Toggle fullscreen |

---

## Building from Source

See [`docs/BUILDING.md`](docs/BUILDING.md) for full build instructions using `build.py` and your own legally dumped USA `GRUE78` disc.

### Repository Layout

| Path | What it is |
| :--- | :--- |
| `build.py` | Builds the port from source with your own disc |
| `game.json` | Game ID, `main.dol` digest, and lift options |
| `versions.json` | Pinned host, renderer, lifter, and SDL3 revisions |
| `lift/` | Translation recipe and Direct GX profile |
| `launcher/` | Standalone Linux and Windows launcher |
| `android/` | Standalone Android arm64 launcher |
| `packaging/`, `tools/` | Single-file packaging and verification scripts |
| `docs/` | Build guide (`BUILDING.md`), bring-up log (`STATUS.md`), and screenshots |

---

## License & Provenance

This repository is licensed under **GPL-3.0-only** (`LICENSE`). Third-party components and their licenses are listed in [`PROVENANCE.md`](PROVENANCE.md) with full license texts in `LICENSES/`. No game code or copyrighted game assets are included; the game belongs to its respective owners.
