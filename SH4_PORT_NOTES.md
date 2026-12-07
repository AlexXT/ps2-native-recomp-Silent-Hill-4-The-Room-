# Silent Hill 4 on ps2-native-recomp — playtest notes

These notes record a successful playtest of **Silent Hill 4 – The Room** with this
recompiler. No game files, disc images, extracted data, generated C++ or built
programs are included here. You must supply your own legally obtained disc.

## Tested game

| Item | Value |
| --- | --- |
| Game | Silent Hill 4 – The Room |
| Region / serial | Japan, `SLKA-25149` |
| Boot ELF on disc | `SLKA_251.49` |
| Disc CRC used by the patch tool | confirm with `scripts/pnach.py crc games/<name>/disc/<elf>` |
| Also briefly tested | E3 trial, `SLUS-208.73`, CRC `731044E3` (boots and reaches its stage menu) |

## Result

The Japanese retail build recompiled and plays. With the standard test pipeline
(`port.sh ... --native-only`) the game boots, plays the opening, shows the Japanese
main menu (New Game / Continue / Load / Options), and runs at full speed. During
the first run the recompiler translated several pieces of code that the static
pass had not seen (`0x00328350`, `0x00328510`, `0x00328580`, `0x00328E38`,
`0x00328E80` and others) and switched them in; this is the project's normal
test-run behaviour.

The E3 trial (`SLUS-208.73`) also boots and reaches its three-entry stage menu
in the same runtime.

Known cosmetic/operational notes:
- A fresh memory card makes the game show a Japanese "no memory card / start
  anyway?" prompt on first boot. Choose the left option (Yes). The card is
  created when the game next saves.
- On slower moments the host may log that audio ran dry; this happens while a
  newly discovered code window is being translated and compiled.

## Building on Windows (what needed changing)

The project's Windows path expects llvm-mingw (installed by `scripts/bootstrap.ps1`).
The following small changes were needed here and are present in this fork:

1. `CMakeLists.txt`, in the top-level `if(WIN32)` block:
   - `add_compile_definitions(NOMINMAX)` — stops the Windows `min`/`max` macros
     from breaking `std::min`/`std::max` calls in the host and recompiler code.
   - Link `ps2runtime` and `ps2hwprobe` without `pthread` and `m` on Windows;
     those are Unix library names and lld-link reports `pthread.lib` / `m.lib`
     as missing.
   - Use `-Wl,/STACK:16777216` instead of `-Wl,--stack,16777216`; the latter is
     GNU-ld syntax and lld-link treats the byte count as a filename.
2. `scripts/runtime.sh`, in `shared_runtime()`:
   - If `libps2runtime.a` is missing but `ps2runtime.lib` exists, use the latter.
     On this Windows toolchain the runtime archive is named `ps2runtime.lib`.

After `bootstrap.ps1` / `setup.sh --native-only`, build a game with:

```sh
bash scripts/port.sh sh4retail "path/to/Silent Hill 4 SLKA-25149.iso" --native-only
```

and run the printed `ps2run` command.

## What is still open

Nothing in this note claims a complete playthrough. Only boot, menu and the
opening were exercised. The three-area E3 trial menu was investigated, but the
extra areas in that build need per-area entry/flag setup that the trial does not
contain; that work is separate from the retail playtest above.
