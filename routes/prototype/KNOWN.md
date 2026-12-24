# prototype: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people.

## Menus

- 2026-12-03: 2026-12-03: pause menu = map + LOGS, KEYBOARD, OPTIONS, SAVE, QUIT (the greyed ones are skipped by Down). OPTIONS opens on AUDIO; Q switches to VIDEO. Music: MUSIC row, Left x14 (no lit handle = zero), Esc, SAVE. VIDEO has no blur or screen-effect switch. A first launch with no profile plays an intro video before the title (Enter skips).
- 2026-12-17: the title can say PRESS START BUTTON even with no pad plugged in (none found by XInput); the keyboard warning still follows: Enter, ~6 s, Enter, then run --from 3. The load list now holds two saves: 01 EASY (the test save) and 02 NORMAL, and the cursor starts on 02: press Up before running --from 13.
- 2026-12-24: **the whole way with pretend Quest buttons (mod b020 or later), no real mouse or keyboard**. The game's window MUST be in front (corrected the same day: behind another window it throws every press away and the title drifts into its trailer; `infront.py set` puts it there, `to_play.sh` does it by itself): `prototype-vr/dev-archive/tools/to_play.sh` starts the game and loads save 01; `pt.py` is the driver under it. By hand: title = menu held 0.9 s (Start), A, A (two warnings), stick down 0.08 s to CONTINUE, A, stick up 0.08 s to save 01, A, A (yes), ~14 s, A (continue), A, A (the film). One menu row = the stick for 0.08 s; 0.2 s moves two. Back = Quest X (the game's B).
- 2026-12-24: quit from play: menu held 0.9 s, four rows down (QUIT; greyed rows are skipped), A, one row down to QUIT TO DESKTOP (two when RESTORE CHECKPOINT is listed: look), A, one row down, A. Use the thumb-rest D-pad (`rest+rs:0,-1:0.08`): it is never turned by the held view. Script: `prototype-vr/dev-archive/tools/quit_game.sh`. In every menu the screen's B (back) is Quest X; Quest B is the attack button and does nothing there.

## Controls

- 2026-12-03: 2026-12-03: the game reads the KEYBOARD through DirectInput and imports XInput by number: keys sent by window message (behind other windows) do not reach it; SendInput with the game in front does. The number pad is unbound (mod hotkeys).
- 2026-12-17: the mod's numpad-dot key (culling and markers off/on) is pressed with the key name numpaddot; the mod's log says HEADPOSE markers: ON/OFF.

- 2026-12-23: gamepad, read from the game's files: A jump, X attack, B grab, Y special attack, left bumper power menu, right bumper disguise powers, right trigger sprint, right stick click default camera, Start pause, Back web of intrigue, D-pad the last four powers. The game asks for a pad on every update, so one may be plugged in (or pretended) at any time, also after the title.

## Save spot

- 2026-12-03: 2026-12-03 Build PC: one slot, 'Memory in Death' / Day 18 street, EASY; continue_from_main_menu.json loads the FIRST slot.

## Hazards

- 2026-12-03: 2026-12-03: on a fast PC the Enter on the autosave warning can come before the box takes keys (a 1 s pause added). On Day 18 Alex is attacked while idle: health runs down during long still-camera tests. Every quit after the OpenXR Simulator ran ends in the simulator's own fail-fast (a Windows crash box).
- 2026-12-03: 2026-12-03: on a screen at 200% scaling Windows doubles the 1280x720 window and the pictures come out a quarter wrong: give prototypef.exe the HIGHDPIAWARE compatibility flag (per PC). The window itself comes from Steam launch options 'windowed width=1280 height=720' (per PC).
- 2026-12-05: 2026-12-05: when the OpenXR Simulator steals the front at launch, Windows can refuse the game the front altogether; one real mouse click on a FREE part of the game window (check nothing else covers it) gives it back, then run the route --from the lost step.
- 2026-12-05: with a pad plugged in, the first launch screen is an intro video, then the title says PRESS START BUTTON (the route's title checkpoint misses it) and the keyboard warning never comes: Enter, wait ~6 s, Enter, then run --from 5 (autosave warning).
- 2026-12-17: Menu-o-matiC's own window picture (look) came back black while the game ran off the screen; the game's connector picture (bridge screenshot) works then.
- 2026-12-21: the pad warning screen: after the intro video press Enter, wait about 6 s, Enter, then run launch_to_main_menu --from 5 — worked first time (Lanes 0.137.4).
- 2026-12-24: Alex heals when he is let alone for a while (the bar grew by a third in half a minute); running sideways for ten seconds gets him out of the first fight. Pausing (menu held) stops the clock while you think.
- 2026-12-24: with a REAL headset the connector's `head` command does nothing (the headset wins); turn the view with the right stick, or use the simulator.
- 2026-12-24: every quit after a headset session, Virtual Desktop as well as the simulator, ends in a crash AFTER the game has closed (5 of 5; saves untouched). The game's own quit is still the right way out.

## What failed

## Tool ideas

- 2026-12-03: 2026-12-03: Menu-o-matiC needs a numpad-dot key; windowcheck could spot a Windows-scaled window and say 'set HIGHDPIAWARE'.
- 2026-12-05: 2026-12-05: Menu-o-matiC could do that click itself when focus() fails: check WindowFromPoint is the game, click there, put the cursor back.
- 2026-12-17: run needs a way to launch only (a relaunch outside the route got no Collector card), and an option to pick a load slot by number.
