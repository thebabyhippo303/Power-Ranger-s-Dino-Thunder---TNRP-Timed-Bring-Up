# Power Rangers: Dino Thunder · GameCube to Linux - Windows & Android coming soon

A native static-recompilation port of **Power Rangers: Dino Thunder**
(GameCube, USA, `GRUE78`) built with the TNRP method: the game's PowerPC
code is lifted ahead of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)
commit `70c9e2c`**) and compiled to a native module, and a GPL-3.0 host supplies guest
RAM, the Flipper device registers, timing and interrupts, pads, memory card,
disc and the audio DSP's work. Graphics go only through
**[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence)
(EoP)**, the TNRP Vulkan renderer, opened as a GX window session. There is no
emulator and no interpreter anywhere in this tree, and no fallback path: an
unlifted guest address, an unknown device register or an unrecognised DSP
command is a loud stop that names itself. You supply your own disc.

[Quick start](#quick-start) · [Launcher](#launcher) · [Controls](#controls) ·
[Status](#status) · [Changes made to Eye of Providence](#changes-made-to-eye-of-providence) ·
[Timed development](#timed-development)

## Mission 1 gameplay

| | |
|---|---|
| ![The intro movie: the Rangers, decoded by the game's own Bink player](docs/screenshots/intro.png) | ![The title screen: Press START](docs/screenshots/title.png) |
| ![The prompt: "Are you ready to start Mission 1?"](docs/screenshots/mission-1.png) | ![The Tyranno Zord in Reefside at night](docs/screenshots/reefside.png) |
| ![The briefing: "Mesogog's forces will be looking for us, so we'll have to move fast."](docs/screenshots/mesogog.png) | ![A Power Cell's beam of light ahead of the Zord](docs/screenshots/power-cell-beam.png) |
| ![The goal: "Grab all of the Power Cells."](docs/screenshots/power-cells.png) | ![A Power Cell taken: "Great! Tyranno's power levels have increased."](docs/screenshots/power-up.png) |

Captured directly from the Linux port in the EoP window, at 1× (640 × 480),
with the performance overlay on, played with the keyboard.

**Verified so far** — boot through the controller check and the legal
screen; the intro movies (the game's own Bink player writes each frame into
the XFB from the CPU, see "Changes made to Eye of Providence"); the title
and the Main Menu at 60 FPS; Mission 1's prompt and briefing; in control of
the Tyranno Zord in Reefside, collecting Power Cells (the game's "power
levels have increased"); on the 0.1.5 release, Play Adventure resumed from the
card, the Tyranno Zord walked through Reefside at night toward the Red
Mission Beacon (the game's tar rule, "Your Zord can't jump while in tar",
and a power pylon knocked down on the way). Play stopped there, before the
first fight. Not verified yet: a fight (Mesogog's forces were
not met), saving the mission's progress (the Power Cell run was never
saved), a game started with
the launcher's PLAY button, a controller, speaker output, Windows and
Android. The intro movies play on the Eye of Providence 0.1.5 release (checked
from boot off screen, 2,358 frames, no flashed frame); setup now downloads
0.1.6, on which this game was not re-run.

## No game code or assets are in this repository

You need your own disc of the USA release (`GRUE78`): a plain ISO, an NKit
ISO, or the 7z/zip archive it came in. Setup checks the game ID and the
SHA-256 of its `main.dol`. Everything made from the disc (the lifted C, the
compiled core, saves, renderer caches) is written to `../work` next to this
checkout and is never committed (see `.gitignore`).

## Requirements

- Linux x86-64 with a Vulkan driver (the renderer needs `libvulkan.so.1`,
  `libpng16` and `libfreetype`; see EoP's `REQUIREMENTS.txt`).
- Clang 20 (or clang), CMake 3.25+, Ninja, Python 3.12+, git, curl, patch,
  binutils (`nm`).
- For the launcher window: `python3-gi` with GTK 3. For archives: `7z`.
- Memory for the lift: this game has 11,297 functions (RenderWare and Havok
  make the executable large); the core was lifted and compiled on a desktop
  with 32 GB (16 jobs, 756 s). Plan for at least 32 GB, or a large swap.

On Ubuntu:

```sh
sudo apt-get install build-essential git cmake ninja-build clang-20 python3 python3-gi \
  gir1.2-gtk-3.0 p7zip-full curl libvulkan1 libpng16-16t64 libfreetype6
```

## Quick start

```sh
# 1. Once: download Eye of Providence 0.1.6 (checksum pinned), build the host,
#    unpack and check your disc, lift and compile the game (all into ../work).
scripts/setup.sh "/path/to/your/Dino Thunder disc or archive"

# 2. Play: the graphical launcher ...
scripts/launcher.sh
#    ... or straight from the command line
scripts/run.sh

# optional: a "Play Power Rangers: Dino Thunder" desktop entry with your disc's banner as icon
scripts/desktop.py
```

| Script | What it does |
|---|---|
| `scripts/setup.sh [DISC]` | Checks the tools, gets Eye of Providence, builds the host, stages your disc and lifts the game |
| `scripts/build_eop.sh` | Downloads the Eye of Providence 0.1.6 release and checks its SHA-256 (`EOP_FROM_SOURCE=1` builds tag v0.1.6 instead) |
| `scripts/build_host.sh` | Builds `build/dt-gc` |
| `scripts/make_core.sh DISC` | Lifts `main.dol` into one native core at `-O2` |
| `scripts/run.sh [DISC] [options]` | Plays: checks the disc, builds what is missing, starts `dt-gc` with the core and the renderer |
| `scripts/launcher.sh` | The GTK launcher |
| `scripts/desktop.py` | A desktop entry with the disc's banner |

The lift makes one native core from `main.dol` (this game has no REL
modules). `EOP_LIB=/path/to/libsagas_live_graphics.so` uses a renderer
library you already have, for example one built with the change below.

### Launcher

![The launcher: disc GRUE78 verified, Eye of Providence 0.1.4 (release), host built, one core lifted (main.dol); internal resolution, full screen, vertical sync, performance overlay and volume](docs/screenshots/launcher.png)

**Choose disc…** takes an ISO, NKit ISO or an archive (unpacked once into
`../work/disc`); the cover is your disc's own banner. **Set up…** runs
`scripts/setup.sh` with a live log. **PLAY** starts the game with the
settings on the right: internal resolution 1× to 6×, full screen, vertical
sync, the performance overlay (on by default) and volume. These are Eye of
Providence settings: the launcher writes them to the renderer's files in
`../work/eop/user` before each start, and the in-game **F1** menu changes the
same files. **Controls** lists the keys, **Saves folder** opens
`../work/saves`. If the game stops, the launcher shows the last lines of its
log.

## Controls

The port's key table (the launcher's **Controls**):

| Keyboard | GameCube |
|---|---|
| Arrow keys | Control stick |
| `X` | A |
| `Z` | B |
| `C` / `S` | X / Y |
| `D` | Z |
| `Q` / `W` | L / R |
| `I` `J` `K` `L` | C-stick |
| `T` `F` `G` `H` | D-pad |
| `Return` | Start |
| `F5` / `F7` | Save state / load the newest state |
| `F1` / `F3` / `F11` | Renderer menu / performance overlay / full screen |

The game draws its buttons as glyphs. From its own text: the confirm button
selects and continues and is also the jump (press it again in the air for
the Air Jump); the C-stick turns in menus; other prompts name the Dino Blast
and the Ground Stomp. Which pad button each of those glyphs is has not been
proven yet, so this README does not guess. A controller works as player 1
through the renderer's SDL3 input; bind buttons in F1 → Controls.

## Save states

**F5** saves a state and **F7** loads the newest one; the F1 menu's Save and
Load do the same. States are `*.dtstate` files in `../work/states`
(`--state-dir DIR` puts them elsewhere), and `--load-state FILE` starts the
game from one. A state holds the whole machine (CPU registers, main RAM,
ARAM, every device the host models, the Direct GX gather state and the GX
register file); the memory card is never part of a state. A state belongs
to one lift of the game; another is refused with the reason. Checked in the
attract demo: F5, the demo flew on, F7 put it back at the saved moment.

## Status

**Mission 1 is reached natively**: the Tyranno Zord in Reefside, taking
Power Cells, driven in the EoP window on Linux; the game's AX audio frames
are mixed by the host; the intro movies play through the game's own Bink
decoder. A fight has not been reached. `docs/STATUS.md` has the exact
verified list, the stops met and how each was closed.

## Bring-up notes

- **Function boundaries** from dtk's `dol split` (10,998 functions; the
  lift found 11,297), SDK names by code signature against Harvest Moon,
  Super Mario Sunshine and Falsebound Kingdom (716 named). The GX library
  was proven word for word against Harvest Moon's (2003 SDK).
- **DSP microcode by fingerprint only.** This game's AX (0x1EC0 bytes, fnv
  `df45d3dc…`, AX library Dec 2 2003) is accepted by its fingerprint; before,
  anything that was not JAudio was taken for AX. A voice that turns on the
  newer low-pass block stops loudly (not applied yet).
- **GP FIFO breakpoints.** The game paces its ring of frames with
  `GXEnableBreakPt`; the host keeps the FIFO pointers in step with the typed
  stream (no FIFO bytes exist), maps a breakpoint to a stream position,
  reports it in CP status and raises the CP interrupt. The CP register map
  was corrected on the way (base 0x20, end 0x24).
- **One CPU core per game.** Each running port takes its own CPU core
  through a lock (`/dev/shm/nimbus-gc-core<N>.lock`), so a second game
  started beside it takes the next free one.

## Performance

No route has been measured for this port yet. What the overlay showed while
playing on the laptop (Intel Core Ultra 7 155H, Arc graphics, Linux,
renderer at 1×): 60 FPS in the menus and most of Mission 1, Max (headroom)
between about 125% and 460%. It does not always hold full speed: in heavier
stretches of Mission 1 the overlay showed 25–45 FPS with Speed at 47–88%.
Finding where that time goes (a profile of the CPU thread and the renderer)
is the next performance step; a recorded route with uncapped and paced
numbers, 1% lows and frame times is still to do.

## Replay and diagnostics

Run options: `--frames N`, `--seconds N`, `--uncapped`, `--status-every N`,
`--trace-{mmio,spr,di,si,dsp,exi} N`, `--save-dir DIR`, `--card-a FILE`,
`--eop-dir DIR`; see `build/dt-gc --help`. `--frames` and `--seconds` only
stop a run; only `--uncapped` lifts the real-speed pacing.

The pad of channel 1 can be recorded and replayed by video field:
`DT_PAD_RECORD=FILE` writes `FIELD BUTTONS X Y` lines, `DT_PAD_REPLAY=FILE`
plays them back and then hands the pad back to live input. Other switches:
`DT_TRACE_PAD`, `DT_TRACE_MC`, `DT_TRACE_PERF`, `DT_TRACE_FIN=LO:HI`,
`DT_TRACE_AXPB` (the AX parameter blocks), `DT_DUMP_RAM=FILE`,
`DT_FRAME_LOG=FILE`.

No recorded route ships yet.

## Smoke test

```sh
tests/smoke.sh ../work/ppc/native/*.so /path/to/disc.iso /path/to/libsagas_live_graphics.so 120
ctest --test-dir build --output-on-failure   # Hashi gc-dev contract test
scripts/gate.sh                               # source rules (EoP required, no FIFO path)
```

## Source layout

| Path | What |
|---|---|
| `host/gc_host.cpp` | The host: DOL/disc loader, Flipper device model (CP/PE/VI/PI/MI/DSP+ARAM+AI/DI/SI/EXI/GP), timing and interrupts, FIFO breakpoints, the EoP session (Direct GX records, audio, pads, overlay numbers), memory card, IPL RTC/SRAM/font, the CPU core lock |
| `host/gc_ax.cpp` | The AX DSP microcode's frame work: command lists, voice decode (ADPCM/PCM), resampling, mixing, AI-DMA output |
| `lift/` | The lift profile and the Direct GX descriptor |
| `launcher/launcher.py` | The GTK launcher (`--check` prints what is ready without a window) |
| `scripts/` | Setup, play, launcher, desktop entry, renderer, host and core builds, disc check (`dtdisc.py`), source gate |
| `third_party/hashi/` | Vendored Hashi components (GPL-3.0): `gc-dev` (DTK, memory card, SRAM) and `gc-cheats` |
| `docs/STATUS.md` | What is verified, the stops met and how each was closed |

## Timed development

Clock started 2026-12-18 19:42:21 CST. Times are from then.

- **T+0** — Disc intake: `GRUE78`, an NKit ISO in a 7z archive, 780 files
  (704 audio streams, 21 Bink movies), no REL modules, SDK of Nov/Dec 2003.
- **T+1 min** — The Yu-Gi-Oh! The Falsebound Kingdom host, scripts,
  launcher and tests, renamed for this game (`dt-gc`, `DT_*`).
- **T+4 min** — The Direct GX profile: `GXBegin` proven against Harvest
  Moon's.
- **T+6 min** — DSP microcode by fingerprint only.
- **T+41 min** — GP FIFO breakpoints and this game's AX microcode: first
  picture (the legal screen), the intro movies, the Main Menu at 60 FPS.
- **T+45–55 min** — Mission 1: the prompt, the briefing, the Tyranno Zord
  in Reefside.
- **T+2 h 12–23 min** — Mission 1 again: Power Cells collected ("Tyranno's
  power levels have increased").
- **T+2 h 30 min** — One CPU core per game (the core lock).
- **T+4 h 42 min** — No machine path in `lift/dgx.json`.
- **T+5 h 00 min** — The Eye of Providence 0.1.4 release in place of a local
  build; the launcher's lift line corrected (no REL modules); this README in
  the template's structure, with pictures from the play.

## Changes made to Eye of Providence

This game's Bink player decodes each movie frame straight into the XFB from
the CPU, as on the console, with no GX draws. Eye of Providence 0.1.4 and
earlier showed only pictures the GPU made, so these movies stayed black.
Made for this port and released in **Eye of Providence 0.1.5** (tag commit
`2da1430`); `scripts/build_eop.sh` now downloads and checks 0.1.6, which carries them:

- [`49ef132`](https://github.com/thebabyhippo303/eye-of-providence/commit/49ef132):
  a display copy remembers the guest RAM it covers; when the CPU has written
  a picture there since, that picture is shown, uploaded in time for the
  same frame.
- [`1824c61`](https://github.com/thebabyhippo303/eye-of-providence/commit/1824c61):
  only the copy's own rows count (Cars uses the rows past its copy for other
  data and flashed green frames).
- [`2da1430`](https://github.com/thebabyhippo303/eye-of-providence/commit/2da1430):
  memory still zero is shown black, not green. This game's Bink player draws
  its first frame from the top down, and two half-drawn frames had flashed
  green below the drawn rows.

## License and provenance

The host, scripts, launcher and documents are **GPL-3.0-only** (`LICENSE`).
The vendored Hashi components are GPL-3.0, as upstream Hashi now is
(`third_party/hashi/LICENSE`). Nimbus Lifter (pinned commit `70c9e2c`),
Eye of Providence (0.1.6 release) and the game disc are not bundled and stay
under their own terms. The host started from the Yu-Gi-Oh! The Falsebound
Kingdom port, whose lineage goes back through Harvest Moon: A Wonderful
Life and Super Mario Sunshine to Beyblade VForce; no emulator code is used
and no decompilation of this game. Exact revisions and borrowed components
are in `PROVENANCE.md`.
