# Issue draft: Silent Hill 4 (SLKA-25149) boots and plays

**Title:** Playtest: Silent Hill 4 – The Room (Japan, SLKA-25149) boots to main menu

**Body:**

I tried the recompiler on Silent Hill 4 – The Room (Japanese retail disc, serial
`SLKA-25149`, boot ELF `SLKA_251.49`) on Windows.

It works. The game boots, plays the opening, shows the Japanese main menu
(New Game / Continue / Load / Options), and runs at full speed as far as I
tested. The test runs found several bits of code the static pass had not seen
(around `0x328350`–`0x328E80`) and translated them in; after that it continued
normally.

Also briefly tested the E3 trial (`SLUS-208.73`, CRC `731044E3`): it boots and
reaches its three-entry stage menu in this runtime too.

PC: Windows 11, Intel Core i5-13600K, Intel Arc A750, 32 GB RAM.

Known small things:
- A new memory card triggers a Japanese "no card / start anyway?" prompt; the
  left option continues.
- While a new code window is being translated, audio can run dry briefly.

I also needed these small Windows fixes in my build, which may be worth upstream:
- add `NOMINMAX` on Windows so `std::min`/`std::max` are not replaced by macros;
- do not link Unix `pthread`/`m` libraries on Windows;
- pass the stack size as `-Wl,/STACK:16777216` (lld-link syntax);
- in `scripts/runtime.sh`, accept `ps2runtime.lib` when `libps2runtime.a` is not
  produced.

These are in my fork's `SH4_PORT_NOTES.md`. Happy to send logs if useful.
