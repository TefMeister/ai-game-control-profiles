# hard-reset-redux: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people. The 2011 game has its own folder, `hard-reset`; much of its menu knowledge is a first guess here.

## Menus

- 2026-12-30: Start `hr.x64.exe` from its own folder with the environment values `SteamAppId` and `SteamGameId` = 407810 (Steam running): the window is there
  in about 3 s, no launcher, no install step.
- 2026-12-30: The title screen ("Press any key to start") is up within 25 s and waits. Space posted to the window as a message works, with another
  window in front; about 6 s later the main menu is there.
- 2026-12-30: Main menu, 1280x720: New game y 281, Resume game 314, Load game 347, Profile 380, Options (x 576) and Extras (x 702) 413, Exit to system 468; the
  column is at x 638. With no save, Resume and Load are dimmed.
- 2026-12-30: Quit from the main menu: an ordinary close message to the window ends the game in under a second, nothing left running. Not tried from inside a level.

## Controls

- 2026-12-30: Settings folder: `Documents/Hard Reset Redux/` (`profiles.cfg` names the profile, `profiles/<name>/config.cfg`). It can be made before the first start.
- 2026-12-30: Window: `r_fullscreen "0"`, `r_fullscreen_modes "1280x720"`, `r_fullscreen_aspect "2"`, `r_win_pos_x/y`: measured 1280x720 inside, windowed, at the very
  first start; the game kept the values.
- 2026-12-30: The console is Ctrl + the key left of 1, says the game's own patch notes; `_version` prints the version. Not tried yet.
