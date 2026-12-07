# Silent Hill 4 — native recompilation (PS2)

A fan project that turns **your own** PlayStation 2 copy of *Silent Hill 4 – The Room*
into a native Windows or Linux program. The Emotion Engine's MIPS code is translated
to C++ ahead of time and compiled for your machine; a small runtime reimplements the
rest of the console (graphics, sound, disc, pads, memory card). This is not an
emulator and it contains no game data — you must supply your own legally obtained disc.

Built on [exoteric33/ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp),
which in turn builds on [ps2-web-recomp](https://github.com/snuri00/ps2-web-recomp)
by Samir Nuri (MIT). Upstream credits remain in the Git history and in the links below.

## What has been tested here

| Disc | Serial | Result |
| --- | --- | --- |
| Silent Hill 4 – The Room (Japan) | `SLKA-25149` | Boots, opening movie, full Japanese main menu (New Game / Continue / Load / Options), gameplay. Runs at full speed. |
| Silent Hill 4 – The Room (E3 trial) | `SLUS-208.73`, CRC `731044E3` | Boots to the three-entry stage menu in the same runtime. |

The Japanese retail build was recompiled straight from the disc with no game-specific
code added to the runtime. During exploration the tool discovered and translated a few
extra code windows on first run; that is normal and is cached for later runs.

Full details, including the exact Windows build fixes, are in [SH4_PORT_NOTES.md](SH4_PORT_NOTES.md).

> **Note:** this fork focuses on SH4. The upstream project supports many other PS2
> games; see the [upstream README](https://github.com/exoteric33/ps2-native-recomp).

## Requirements

- Your own PS2 disc image of Silent Hill 4 (`.iso`). No disc image is included here.
- Windows 10/11 or Linux.
- On Windows: Git for Windows (Git Bash), CMake, Ninja, Python 3 and an llvm-mingw
  (UCRT) toolchain. `scripts/bootstrap.ps1` installs what is missing.
- On Linux: CMake, Ninja, Python 3, SDL2 development files and a Vulkan driver.

## Windows: one-time setup

From a Git Bash shell in this repository:

```sh
bash scripts/setup.sh --native-only
```

This downloads the build tools it needs and builds the recompiler helpers. It does
not touch your game disc.

The fork includes small Windows portability fixes in `CMakeLists.txt` and
`scripts/runtime.sh`; they are documented in [SH4_PORT_NOTES.md](SH4_PORT_NOTES.md).

## Building Silent Hill 4 from your disc

Point `port.sh` at your own ISO. The first argument is a short game name; the second
is the path to the disc image:

```sh
bash scripts/port.sh sh4retail "/path/to/Silent Hill 4 SLKA-25149.iso" --native-only
```

The pipeline:

1. reads the disc and finds the boot ELF (`SLKA_251.49` on the Japanese disc);
2. extracts it to `games/sh4retail/disc/`;
3. translates the machine code to C++ in `generated/sh4retail/`;
4. runs the game headless for a few rounds to find code the static pass missed;
5. builds the native runner `build/native-sh4retail/ps2run` (or `ps2run.exe`).

The printed command at the end starts the game. In Git Bash on Windows:

```sh
build/native-sh4retail/ps2run \
  --disc "/path/to/Silent Hill 4 SLKA-25149.iso" \
  --window \
  --game-dir games/sh4retail \
  --memcard games/sh4retail/sh4retail.ps2
```

Replace the paths with your own. On first boot the game may ask, in Japanese,
whether to start without a memory card; choose the left option (Yes). The card
file is created when you save.

To build the E3 trial instead, use its ISO and `SLUS_208.73` same way, with a
different game name so the two builds stay separate:

```sh
bash scripts/port.sh sh4e3 "/path/to/Silent Hill 4 E3.iso" --native-only
```

## Playing

- `F1` opens the quick menu (keys, quick save/load, full screen).
- Keyboard and mouse work; a game controller works through SDL2.
- `F5` / `F8` are quick save and quick load; `F11` toggles fullscreen.
- The game's own memory card is a `.ps2` file you pass with `--memcard`.

Performance depends on your machine. The first visit to a new area may stutter
while newly discovered code is translated; subsequent runs use the cached result.

## Repository layout (fork-specific)

| Path | What it is |
| --- | --- |
| `SH4_PORT_NOTES.md` | Tested discs, exact results, Windows fixes, known limits |
| `UPSTREAM_REPORT.md` | Draft of the upstream playtest issue that was filed |
| `CMakeLists.txt`, `scripts/runtime.sh` | Small Windows build fixes used by this fork |
| Everything else | Upstream recompiler and runtime, unchanged in spirit |

No game files, disc images, extracted data, generated C++ from a game, or built
programs belong in this repository. Keep generated output and discs on your own machine.

## Credits and legal

This is an unofficial, fan-made recompilation project, not affiliated with Konami
or Sony. Silent Hill 4 and its assets belong to their owners. The recompiler and
runtime come from [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp)
by exoteric33, which builds on Samir Nuri's MIT-licensed
[ps2-web-recomp](https://github.com/snuri00/ps2-web-recomp). See the upstream
repository for the full credits and license notices.
