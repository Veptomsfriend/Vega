# Vega Menu (fixed build, 2026-12-15)

Vega Menu is **Gauty's** mod for the Kronos BO7 client (menu layouts, backgrounds, HUD editor, Enhancements).
This private repo holds a fixed build of Gauty's v1.1 with bug fixes and performance work.

## Install

1. Unzip `vega_menu_fixed_2026-12-15.zip`.
2. Put the `vega_menu` folder in `kronos\mods\` (replace the old one).
3. Enable "Vega Menu" in the Kronos Library.

## What changed

- Bug fixes from a full sweep of the mod, and unused files removed.
- Menu speed: the Enhancements tick (and three other loops) ran hundreds of times a frame because the game's work
  queue calls queued functions many times a frame; they now run on a clock (every 100 ms to once a second).
  Vega's measured menu cost fell from about 900 ms to 100-180 ms per 10 seconds.
- The Vega Guide opens by itself only once, ever; after that it is the VEGA GUIDE button in the Zombies menu.

The zip is stored with Git LFS (it is over GitHub's 100 MB file limit).
