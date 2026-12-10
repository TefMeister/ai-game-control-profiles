# Heavy Rain: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people.

## Windowed by its menu, the music, the way in and out (folded from the inbox, note of 2026-10-11)

- `user_setting.ini` is rewritten at launch, not obeyed: ScreenMode 2 or 1 with 1280x720 still started borderless
  1920x1080 `[verified-live 2026-10-11, n=3]`.
- **Windowed 1280x720 by the menu** (fractions of the full-screen window): Options (0.363, 0.486) -> Graphics
  (0.385, 0.615) -> Display Mode right arrow (0.401, 0.385) once = WINDOWED -> Resolution left arrow (0.241, 0.325),
  12 steps from 1920x1080 down to 1280x720 (read each) -> F -> click YES at (0.195, 0.703) of the new window inside the
  15 s timer. Kept on the next launch `[verified-live 2026-10-11, n=2]`.
- **Music off:** Options -> Sound (0.808, 0.5) -> MUSIC down arrow (0.456, 0.596), about 3 per click, to 0 -> Enter.
- **In:** main menu, click CONTINUE (0.67, 0.2); ~35 s to the opening bedroom scene. **Out:** WM_CLOSE, then OK on the
  box, works from play `[verified-live 2026-10-11, n=2]`.
