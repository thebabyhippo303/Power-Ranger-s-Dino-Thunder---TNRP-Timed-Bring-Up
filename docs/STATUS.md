# Status

## Timeline (2026-12-18, CST)

- 19:42:21 timer start. Disc: `GRUE78` (USA, rev 0), NKit ISO 523,804,672 bytes
  in a 7z archive. `main.dol` 3,234,272 bytes, SHA-256
  `06f94eea…3fe9`, entry `0x8000328C`, text `0x800070E0` +`0x29EDA0`.
  780 files: 704 `.str` (audio streams), 29 `.dff` (RenderWare models),
  21 `.bik` (Bink movies, decoded by the game's own code), 20 `.spd`.
  No REL modules. SDK: AX Dec 2 2003, GX and OS Nov 26 2003, DVD Sep 16 2003;
  Havok inside.
- The Yu-Gi-Oh! The Falsebound Kingdom host, scripts, launcher and tests
  copied and renamed (`dt-gc`, `DT_*`, `scripts/dtdisc.py`); its
  battle-module step removed (this game has no REL modules).
- Function boundaries: dtk 1.9.1 `dol split` finds 10,998 functions
  (RenderWare and Havok make the executable large). SDK names by code
  signature (`sig_name.py`, mirror `tools/gamecube-kit/bin`) against Harvest
  Moon, Super Mario Sunshine and Falsebound Kingdom: 716 named.
- Direct GX profile (`lift/dgx.json`, `dgx_game.py`): this game's GXBegin
  (`8013EB10`, header store `8013EBBC`, `__GXData` at `r2-31312`, GX library
  `8013B834..801430B8`) proven word for word against Harvest Moon's
  (2003 SDK).
- Boot block: the reference (Dolphin OSREPORT) reports
  `Arena : 0x804433c0 - 0x817fbd80` with this disc's apploader (Nov 27 2003);
  the host's FST/ArenaHi rule gives 0x817fbd80 for this disc's FST maximum
  (0x4266). No change needed.
- Lift on the build desktop (Kit 07 `c88fc71`, `-O2`, 16 jobs, 756 s):
  11,297 guest functions, one core `GRUE78.so` (SHA-256 `d4c37375…`).
- First boot stops loudly on the DSP microcode: an AX the host had not
  seen (0x1EC0 bytes, fnv `df45d3dc…`, AX library Dec 2 2003). The host now
  accepts only microcodes by fingerprint (before: anything not JAudio was
  taken for AX). This one is accepted; its parameter blocks are 0xF4 bytes,
  read by the frame at the same offsets as before (checked from dumped
  blocks, `DT_TRACE_AXPB`), and a voice that turns on the newer low-pass
  block (PB+0xBA) stops loudly (not applied yet).
- The game then waits forever: it paces its ring of frames with GP FIFO
  breakpoints (`GXEnableBreakPt`, CP 0x3C/0x3E and CP_CTRL bits 1 and 5;
  the callback frees a frame and wakes the drawing thread). The host now
  keeps the FIFO write and read pointers in step with the typed stream
  (no FIFO bytes exist), maps a breakpoint to a stream position, reports it
  in CP status and raises the CP interrupt. The CP register map was wrong
  (0x3C/0x3E were taken as the FIFO base): base 0x20, end 0x24.
- Then the intro movies run (sound mixes, two looping PCM16 voices at
  48 kHz) but the screen stays black: the game's Bink player decodes each
  frame straight into the XFB from the CPU, as on the console. Eye of
  Providence changes (local, not released): see "Changes made to Eye of
  Providence" in the README.
- 20:23 first picture (the legal screen), the intro movies, the Main Menu at
  60 FPS.
- 20:27-20:37 Mission 1 from the Main Menu: "Are you ready to start
  Mission 1?", the briefing ("Mesogog's forces will be looking for us"),
  then in control of the Tyranno Zord in Reefside at night (60 FPS, dips in
  heavier stretches). No fight reached; the run was not saved.
- 21:54-22:05 Mission 1 again: Power Cells taken ("Great! Tyranno's power
  levels have increased"). The overlay showed 25-45 FPS with Speed 47-88% in
  heavier stretches. Not saved; no fight reached.
- 22:12 one CPU core per game: a lock in /dev/shm, so a second running port
  takes the next free core (seen holding core 1; the hand-off to a second
  game not yet exercised).

## 2026-12-19

- 00:24 `lift/dgx.json` names the symbols file only (no machine path).
- 00:40 the Eye of Providence 0.1.4 release downloaded by `build_eop.sh`
  (until now runs used a local build carrying the unreleased XFB change for
  the Bink movies). The launcher's lift line and the script comments no
  longer speak of REL modules (none on this disc). README rewritten in the
  template's structure.
- 2026-12-19 02:35 Eye of Providence 0.1.5 (tag commit `2da1430`, the CPU-written XFB) pinned in `scripts/build_eop.sh`. This game's boot checked on the published 0.1.5 library off screen: no flashed frame.
- 2026-12-19 02:35 Lifter pin: the public Nimbus Lifter `70c9e2c` (known_stops is in it), replacing Kit 07 `c88fc71` (this game needs no known stop, so it never carried the kit patch). The pin was proven on Finding Nemo: relifted on the desktop with the unpatched `70c9e2c`, the core is byte-identical (`842b102c...`).
- 03:00-03:03 on the published EoP 0.1.5 (live stream): logos and the intro movie (Bink) play; title, Main Menu, Play Adventure resumed from the card (Black Ranger: get the Tyranno Zord powered up; go to the Red Mission Beacon). The Zord walked through Reefside at night, the tar slows it and the game says "Your Zord can't jump while in tar" (A is jump), a power pylon knocked down. Speed 75-100% while the laptop throttled (stream load). Stopped there, before the first fight.
- 03:30-03:36 Host updated to the newer GameCube host this port's line continued into (BIONICLE Heroes, Finding Nemo): save states (F5 / F7, --load-state, *.dtstate), the draw-done held behind a pending GPU token, and its CP FIFO register handling; this game's names (DT_*, dt-gc, GRUE78). Checked: boot with the AX microcode accepted, the Bink intro, the attract demo in 3D at 30 FPS, a state saved at field 10840 and loaded back.
- 2026-12-19 08:35 Eye of Providence 0.1.6 (tag commit `d5b8fdf`: a texture copy sampled through a larger texture descriptor sits at its top-left, which puts Budokai's projected shadows back under the fighters) pinned in `scripts/build_eop.sh`. This game was not re-run on 0.1.6.
