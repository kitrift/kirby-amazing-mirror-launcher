# Kirby & The Amazing Mirror — Dedicated PSP Launcher

A single-game launcher for **Kirby & The Amazing Mirror** (GBA) on the Sony PSP.
It wraps a tuned TempGBA core with automatic ROM detection, a Kirby-styled
splash screen, battery saves and native PSP system saves. No emulator menu is
needed: put the ROM in `rom/`, launch the EBOOT, and the game boots.

> This repository contains **no game ROM and no BIOS**. You must supply your own
> legally obtained dumps.

## Features

- **Automatic ROM detection.** Scans the launcher folder and `rom/`, accepts
  USA `B8KE`, Europe `B8KP` and Japan `B8KJ`, then falls back to a title
  containing `KIRBY` plus `MIRROR` or `AMAZING`, and finally an 8 MB / 16 MB
  size check for translations and ROM hacks.
- **SRAM saves.** Kirby & The Amazing Mirror uses 256K SRAM (32 KB). The three
  cartridge codes are forced to SRAM; other builds are detected from the ROM's
  save-type string.
- **Native PSP system saves.** Five slots named `KIRBYAMM0000` … `KIRBYAMM0004`
  with the title **Kirby & The Amazing Mirror**, a timestamp and a live
  screenshot thumbnail.
- **Battery saves and save states.** Standard `.sav` files live in `SAVES/`;
  quick states live in `STATES/`.
- **Full-screen 480×272 output.** Nearest-neighbour scaling, with an optional
  uniform 1.7× mode via `SELECT + RIGHT`.
- **Fast forward.** `SELECT + R` toggles an uncapped run mode.
- **HOME and sleep support.** Exit to the XMB without losing saves; the
  emulator pauses and resumes with the PSP power state.

## Requirements

- A PSP with custom firmware.
- Your own legally obtained **Kirby & The Amazing Mirror** ROM:
  - USA `B8KE`, Europe `B8KP` or Japan `B8KJ`;
  - a translation or hack with a matching title or an 8 MB / 16 MB size.
- Your own legally obtained **16 KB GBA BIOS** (`gba_bios.bin`, exactly
  16 384 bytes).

## Installation

Copy the contents of the release folder to:

```text
ms0:/PSP/GAME/KirbyAmazingMirror/
├── EBOOT.PBP
├── gba_bios.bin
├── dir.ini
├── ICON0.PNG
├── PIC1.PNG
└── rom/
    └── <your game>.gba
```

The launcher also accepts a ROM next to `EBOOT.PBP`. Any `*.gba` filename works.
`SAVES/`, `STATES/`, `SNAPS/` and `CONFIG/` are created on first launch, and
`dir.ini` is recreated if it is missing.

## Controls

| PSP | GBA / action |
|---|---|
| D-Pad | GBA D-Pad |
| `○` | GBA `A` |
| `✕` | GBA `B` |
| `L` / `R` | GBA `L` / `R` |
| `START` | GBA `START` |
| `SELECT` | GBA `SELECT` |
| `□` | Unbound in this build |
| `△` | Unbound in this build |
| `SELECT` + `L` | Native PSP **save** dialog |
| `SELECT` + `D-Pad Down` | Native PSP **load** dialog |
| `SELECT` + `R` | Toggle fast forward |
| `SELECT` + `D-Pad Right` | Toggle full-screen / uniform scaling |
| `HOME` | Exit to the XMB |
| `POWER` switch | Suspend / resume |
| `✕` or `START` on the splash | Skip the intro |

The analog nub is disabled by default; use the D-Pad. Triangle and Square are
intentionally unbound; the GBA controls above and the `SELECT` shortcuts remain
fully available.

## Saves

### Battery save

The game's SRAM is written to `SAVES/<rom-name>.sav` — a standard raw save that
other GBA emulators can read. The launcher flushes it when you exit with `HOME`.

### Native PSP system saves

Five slots are available under:

```text
ms0:/PSP/SAVEDATA/KIRBYAMM0000/
…
ms0:/PSP/SAVEDATA/KIRBYAMM0004/
```

Each slot stores a compressed state in `DATA.BIN` and a `PIC1.PNG` screenshot,
and appears in the PSP savedata utility under **Kirby & The Amazing Mirror**.
The folder name is built as `gameName + saveName`: `KIRBYAMM000` plus the slot
digit `0`–`4`.

### Quick state

`STATES/_kirby_native.svs` is used internally by the native save dialog.

## ROM validation

The launcher scores candidates in this order:

1. exact cartridge code **`B8KE`** (USA), **`B8KP`** (Europe) or **`B8KJ`**
   (Japan);
2. title containing **`KIRBY`** and either **`MIRROR`** or **`AMAZING`**;
3. file size **8 MB** or **16 MB**.

A file with no match is rejected. The built-in diagnostic module (root
`make`) prints the detected code, title, checksum status and size.

## Building from source

Set `PSPDEV` and make sure `psp-config`, `psp-gcc`, `psp-prxgen` and `pack-pbp`
are in `PATH`.

```sh
# Playable launcher (TempGBA core)
make -C vendor/TempGBA -j4
cp vendor/TempGBA/EBOOT.PBP EBOOT.PBP

# Optional: ROM-check diagnostic (separate EBOOT)
make -j4
```

The playable binary is `vendor/TempGBA/EBOOT.PBP`. The root `make` builds the
small diagnostic module and overwrites `EBOOT.PBP`, so copy the vendor EBOOT
again after building the diagnostic.

## Icons

The included art is a custom Kirby-style placeholder. Replace it with your own:

- `ICON0.PNG` — **144 × 80**, PNG;
- `PIC1.PNG` — **480 × 272**, PNG.

The same files are used by the vendor build (`vendor/TempGBA/res/`). The native
save icon is embedded in `vendor/TempGBA/src/savedata_icon.h`; if you change
`ICON0.PNG`, regenerate that header or the save dialog will keep the old icon.

## Repository layout

```text
kirby-amazing-mirror-launcher/
├── EBOOT.PBP              playable launcher
├── dir.ini                runtime folders
├── ICON0.PNG / PIC1.PNG   XMB art
├── PUT_GBA_BIOS_HERE.txt  BIOS placement notes
├── src/main.c             ROM-check diagnostic
├── vendor/TempGBA/        emulator core and playable build
├── vendor/gPSP-mod/       reference gpSP sources
└── rom/                   put your ROM here
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| “No Kirby & The Amazing Mirror ROM found” | Put a `.gba` file in `rom/` or next to `EBOOT.PBP`. |
| “Could not load BIOS image file.” | Add `gba_bios.bin` (16 384 bytes) next to `EBOOT.PBP`. |
| Black screen after the splash | Check the BIOS size and that the ROM is a valid 8 MB / 16 MB dump. |
| Save dialog shows an old slot | Delete `ms0:/PSP/SAVEDATA/KIRBYAMM0000`…`0004` and retry. |
| Game saves do not persist | Make sure `SAVES/` is writable and exit with `HOME`. |

## Credits and legal

- **TempGBA / gpSP** — emulator core, Copyright (C) 2013 GBAtemp users
  Nebuleon, Normmatt and BassAceGold; based on gpSP by Exophase and gpSP Kai by
  takka. Licensed under the GNU GPL v2 or later; see
  `vendor/TempGBA/copyright`.
- **Kirby & The Amazing Mirror** — © Nintendo / HAL Laboratory. All game
  assets, characters and trademarks belong to their respective owners.
- This launcher is an unofficial wrapper and is not affiliated with Nintendo.
  It ships without a ROM or BIOS; use only dumps you are legally entitled to.
