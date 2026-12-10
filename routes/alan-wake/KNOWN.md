# Alan Wake: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people.

## Route checkpoints and the pointer (folded from the inbox, note of 2026-10-11)

- `launch_to_gameplay` step 1 (`remedy_logo`) never matched in four launches (the logo is gone before the look); step 3
  (`title_press_key`) missed twice because the game was already at the main menu. Recovery: look, then `run ... --from 2`
  (title film), `--from 4` (title) or `--from 6` (main menu, Continue Game highlighted) `[verified-live 2026-10-11, n=4]`.
  Tool idea: make step 1 optional, re-mark step 3.
- **Hazard:** after the game window is moved, the mouse pointer over the main menu moves the highlight (to "Episodes").
  Park the pointer outside the window, or look, before the Enter on Continue Game.
- Started with launch options (`-noblur`), Steam may show its "Launch Game with custom arguments" box on the first
  launches; Continue sits at (0.581, 0.602) of Steam's window.
