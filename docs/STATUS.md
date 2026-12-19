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
