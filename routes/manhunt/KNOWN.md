# manhunt: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people.

## Menus

## Controls

- 2026-10-30: X = the game's own first-person look (Cash stands still; any move key drops it). Keys reach the game as posted window messages; mouse moves only through the proxy's manhunt_vr_input.txt ('M dx dy ms'). (2026-10-30)

## Save spot

- 2026-10-30: launch_to_gameplay loads SAVE SLOT 2. On a PC whose only save is in slot 1 the route stops at save_slot_1 (frozen, still the LOAD GAME list): press Enter once to load slot 1; the level checkpoint matches about 60 s later after the opening scene (2026-10-30).
- 2026-10-30: launch_to_gameplay_slot1.json: the same route for a PC whose only save is in slot 1 (no fingerprint on the load list, a 2.5 s pause then Enter). Ran unattended to gameplay in 156 s, most of it the level's opening scene (2026-10-30).

## Hazards

- 2026-10-30: Walking paths (paths/*.json): the shortest path over the level's own AI path graph, gates inserted as waypoints, walked with forward held and small steering turns. born_again_start_to_hdummy (93 m) stops near its end when the tutorial takes the camera to show the dummy hunter; wait for control, then go on. hdummy_to_hbackalley_b ran into a wall corner below gate Gen_E_L_MeshGLeft_(D)01, which sits a floor higher (2026-10-30).

## What failed

- 2026-11-02: On one launch the LOAD GAME / START A NEW GAME screen came up with START A NEW GAME highlighted and launch_to_gameplay_slot1 stopped there as 'frozen': press Up, then Enter, then Enter on the slot.
## Tool ideas

- 2026-10-30: Try skipping the level's opening scene (Enter, Space or Esc while it plays): it is most of the ~2.5 min from launch to control (2026-10-30).

## The OpenXR Simulator's window covers the game (folded from the inbox, note of 2026-10-14)

- With the headset settings in, the simulator opens its preview at 100,100 (1300x415), over the game's window: screen
  checkpoints then see the simulator, and Menu-o-matiC said `frozen` at the main menu and the save list
  `[verified-live 2026-10-14, n=2]`. Move the simulator's window to the right of the game and give the game the front,
  then `run ... --from <step>`; a small watcher doing the move as soon as the window appears made a full replay work
  first time `[n=2]`.
- At 1280x720 (registry `Video\Mode` 8, `Index` 7) the recorded 800x600 route still replayed to the level, every
  checkpoint matched `[verified-live 2026-10-14, n=1]`.
