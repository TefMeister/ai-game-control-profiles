# prototype: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people.

## Menus

- 2026-12-03: 2026-12-03: pause menu = map + LOGS, KEYBOARD, OPTIONS, SAVE, QUIT (the greyed ones are skipped by Down). OPTIONS opens on AUDIO; Q switches to VIDEO. Music: MUSIC row, Left x14 (no lit handle = zero), Esc, SAVE. VIDEO has no blur or screen-effect switch. A first launch with no profile plays an intro video before the title (Enter skips).

## Controls

- 2026-12-03: 2026-12-03: the game reads the KEYBOARD through DirectInput and imports XInput by number: keys sent by window message (behind other windows) do not reach it; SendInput with the game in front does. The number pad is unbound (mod hotkeys).

## Save spot

- 2026-12-03: 2026-12-03 Build PC: one slot, 'Memory in Death' / Day 18 street, EASY; continue_from_main_menu.json loads the FIRST slot.

## Hazards

- 2026-12-03: 2026-12-03: on a fast PC the Enter on the autosave warning can come before the box takes keys (a 1 s pause added). On Day 18 Alex is attacked while idle: health runs down during long still-camera tests. Every quit after the OpenXR Simulator ran ends in the simulator's own fail-fast (a Windows crash box).
- 2026-12-03: 2026-12-03: on a screen at 200% scaling Windows doubles the 1280x720 window and the pictures come out a quarter wrong: give prototypef.exe the HIGHDPIAWARE compatibility flag (per PC). The window itself comes from Steam launch options 'windowed width=1280 height=720' (per PC).
- 2026-12-05: 2026-12-05: when the OpenXR Simulator steals the front at launch, Windows can refuse the game the front altogether; one real mouse click on a FREE part of the game window (check nothing else covers it) gives it back, then run the route --from the lost step.
- 2026-12-05: with a pad plugged in, the first launch screen is an intro video, then the title says PRESS START BUTTON (the route's title checkpoint misses it) and the keyboard warning never comes: Enter, wait ~6 s, Enter, then run --from 5 (autosave warning).

## What failed

## Tool ideas

- 2026-12-03: 2026-12-03: Menu-o-matiC needs a numpad-dot key; windowcheck could spot a Windows-scaled window and say 'set HIGHDPIAWARE'.
- 2026-12-05: 2026-12-05: Menu-o-matiC could do that click itself when focus() fails: check WindowFromPoint is the game, click there, put the cursor back.
