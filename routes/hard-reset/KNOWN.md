# hard-reset: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people.

## Menus

- 2026-10-23: The console key is the one LEFT OF 1 (scan code 0x29; VK_OEM_8 on a UK keyboard layout, VK_OEM_3 on a US one), held with Ctrl. Posting Ctrl + VK_OEM_3 on a UK layout does nothing. Backspace twice after it opens, then the command, then Enter: `quit` closed the game within a second.
- 2026-10-17: Start `hardreset.exe` from its own folder: the window appears in about 4 s, no launcher, no admin prompt (starting through Steam re-runs the DirectX installer, which asks for admin every time).
- 2026-10-17: Intro films: Enter four times, about 3 s apart, reaches the main menu (Escape is not needed).
- 2026-10-17: Main menu "Resume game": left click at 0.497, 0.322 of the window (1280x720 client). The first click after the menu appears can be ignored; click again. "Profile" sits at about y 0.40.
- 2026-10-17: After "Resume game": about 90 s of loading with comic panels, then "Press any key to continue" at the bottom right; Space starts play.
- 2026-10-17: Pause menu: Escape opens and closes it.
- 2026-10-17: Quit: the console (Ctrl + ~), then `quit` and Enter. The console can catch a stray character from the ~ key ("quit?" is then unknown): Backspace a few times and type it again. Closing the window instead can leave the process running.
- 2026-10-17: 2026-10-17: If the main menu is already up after three Enters, a fourth Enter opens New game, then the difficulty list (New campaign). Look after the third Enter. Back out with the Back item at the bottom of each list (Escape did not).
- 2026-11-24: (Redux, GOG, hr.x64.exe): start hr.x64.exe from its own folder; no launcher and no GOG Galaxy needed. Window in about 5 s. Enter three times skips the intro films. A fresh profile asks for a name: type it, then CLICK Ok (Enter and Tab+Enter do not confirm). Main menu: New game, Resume game, Load game, Profile, Options, Extras, Exit to system. Exit to system, then Exit in the box, closes the game within a second.
- 2026-11-24: (Redux) Keys POSTED to the game window (PostMessage WM_KEYDOWN/UP, no focus needed) work in the menus: title screen Enter = main menu; main menu Up, Up wraps to Exit to system, Enter opens the quit box with Exit highlighted, Enter quits within a second. Escape on the main menu does nothing. Helper: hard-reset repo dev-archive/tools/postkey.py.
- 2026-11-24: (Redux) Launch to gameplay with posted keys: Enter (title, after ~10 s), Enter (main menu: New game), Enter (New campaign), Enter (Easy, first in the list), then about 95 s of comic panels while it loads, then Space: play starts in the first street. In the pause menu (Escape) the first Enter only highlights Save game, the second saves (quicksave slot); Down x5 + Enter = Return to main menu (the first Down only highlights Save game; look before Enter), Enter on the Yes box. After a save, main menu Resume game is enabled.

- 2026-11-27: With the Hard Reset VR add-on's HUD panel on (d3d9_hud.txt), the main menu is drawn small on a floating panel and mouse hover did not reach it. What worked: the bridge's `switch aim off` and `switch hud off`, bring the game window to the front, then a real click at 0.497, 0.322 of the client area for "Resume game". The bridge's `in click` and `in move` did not move the game's menu pointer, nor did the cursor moved with the window behind. Arrow keys do not move the main-menu highlight.
- 2026-11-27: 2026-11-27: Main menu after a restart: three Enters, then the first Resume game click about 2 s after the menu appears was ignored again; a second click about 3 min later loaded the level at once. Click, look, click again.
- 2026-11-27: 2026-11-27: The main menu panel sits right of centre: its items are at x 0.586 of the window; New game y 0.28, Resume game y 0.319, Load game 0.36, Profile 0.40; Back in the submenus at x 0.586, y 0.55. A click at x 0.497 can land on the wrong item.
- 2026-12-07: (Redux) With the profile's intro films skipped, ONE posted Enter at 'Press any key to start' reaches the main menu (the old three Enters go too far). Quit by posted keys: wait about 2 s, Up, Up, then Exit to system is highlighted; Enter opens the quit box with Exit highlighted; Enter closes the game in under a second.
- 2026-12-07: (Redux) Telling which main-menu row is highlighted without eyes: average brightness of each row box in the window picture (postkey.py gameshot; rows at window y 312 New game, 346 Resume, 379 Load, 411 Profile, 444 Options, 499 Exit, x 530-760). The highlighted row reads about twice the others (Exit 105-114 against about 50) in every one of three grabs, though the highlight is hard to see by eye.

## Controls

- 2026-11-27: Default keys: F switches gun (CLN / NRG), [ and ] step the weapon mode back and on. The dial beside health shows the mode's name (RIFLE, PLASMA). A first-level "Resume game" save has only the first mode of each gun.

- 2026-11-24: Window: the game rewrites r_win_width / r_win_height from r_fullscreen_modes at start; set r_fullscreen_modes "1280x720" too (game closed) or it comes back at 1920x1080.

- 2026-10-23: With the Hard Reset VR add-on's d3d9_bridge.txt on, the game answers MCP Game Bridge over a named pipe: keys, mouse, console lines, in-game pictures (both eyes) and its log, with another window in front (121 frames in 2 s behind Notepad, keys still taken).
- 2026-10-17: Music volume: `s_sound_musicvolume "0"` in the profile's config.cfg (written while the game is closed). Sound effects: `s_sound_volume`.
- 2026-10-17: Window: `r_fullscreen "0"`, `r_win_pos_x/y`, 1280x720 client, measured windowed.
- 2026-10-17: VR (simulator, VR Bench, mod controls on): the picture follows the head (turns, tilt, lean); the left hand follows the controller left, right, up and down.
- 2026-10-17: VR buttons through the mod: right trigger fire, left trigger alt fire, A jump, B switch gun, X weapon mode back, Y weapon mode on, menu the pause menu (press again to close), left stick forward walks (W, with the mod's keyboard walking), right stick sideways snaps the view 30 degrees.
- 2026-10-17: The game never asked for a game pad while being played (0 asks a second), so walking through a virtual pad does nothing; keyboard walking works.
- 2026-11-27: 2026-11-27: Through the Hard Reset VR add-on's bridge, the weapon-mode keys go in as key codes: in tap 0xdd (next mode, ]) and in tap 0xdb (previous, [); the bridge has no names for the bracket keys. A mode change shows in the add-on log within a second; the morph animation swaps parts at about 0.9 s.

- 2026-11-28: On the OpenXR Simulator the main menu is driven by the arrow keys: Down highlights the next row, Enter takes it, Escape goes back one level. "New game" opens a mode list (New campaign, EX mode, Heroic mode, Survival mode) and then a difficulty list; nothing starts until a difficulty is picked.

- 2026-11-28: Escape on the main menu opens "Are you sure you want to quit the game?" (Exit / Cancel); Escape again cancels it.
- 2026-11-28: The main menu ignores keys for its first few seconds after it appears.
- 2026-11-28: With the Hard Reset VR add-on's log, the screens are told apart by draws a second: intro logos about 360, the main menu's 3D scene 13,000-20,000, a level load under 1,000.
- 2026-11-24: (Redux): profile folder Documents\Hard Reset Redux: profiles.cfg (active_profile = name) and profiles\<name>\config.cfg (cvars, name "value"), binds.cfg, profile.bin. r_win_width/r_win_height are the client size in logical pixels; r_fullscreen "0" is windowed by default.
- 2026-11-24: (Redux) 1280x720 window: the game ignores r_win_width/height at start and asks for a 1920x1080 client; the VR mod (hrvr.ini window_w=1280, window_h=720) resizes it in CreateWindowExA. Measured 1280x720 client.

## Save spot

- 2026-10-17: "Resume game" starts in the alley at the start of the first level, facing down the street.
- 2026-11-24: (Redux) 2026-11-24 quicksave (profile vr) at the start of the first level, facing down the street, rifle in hand.

## Hazards

- 2026-11-24: An administrator window in front (Task Manager) blocks every synthetic click and cursor move: SetCursorPos fails. The game must be in front, or the window under the click must not be an administrator one.

- 2026-10-17: The game pauses whenever its window loses focus.
- 2026-10-17: With a mod that steers the mouse (aiming by the controller) switched on, the menus cannot be clicked: the cursor is moved away 100+ times a second. Switch such aiming on only once in play. (Fixed later the same day in the Hard Reset VR mod: its aim goes quiet when the camera stops answering and puts the pointer back.)
- 2026-10-17: When the window loses focus the game opens its pause menu (Escape closes it).
- 2026-10-17: In the OpenXR Simulator with a mod that turns controller presses into keys, typing in the console picks up extra letters (`quit` came out as `quiwtf`): switch such a mod's controls off before typing console commands.
- 2026-10-17: A mouse pointer left at the screen edge (outside the game window) can make the game minimise on the next key or button press during the comic "Press any key" pages; check the pointer is over the game picture.
- 2026-10-17: In the OpenXR Simulator, the Space key also counts as the right controller's trigger, so a jump (Space) also fires. Not a game or mod fault; a real headset does not do this.

- 2026-10-17: Keys typed for the console while the game had lost focus landed in the pause menu instead and opened the Load game panel, which has a Delete button. Escape backed out; nothing was deleted. Make sure the game is in front before typing, or use a mod that keeps it active.
- 2026-10-17: Sending the window a close message (WM_CLOSE) removes the window but leaves the game running with no window, so only a force-close ends it. Quit through the console instead.
- 2026-11-24: An admin window in front (Task Manager) blocks every synthetic click and cursor move (SetCursorPos fails): the game must be in front, or the window under the click must not be an admin one.
- 2026-11-27: 2026-11-27: The console command start_level <level> typed at the main menu crashes the game (an 'internal application error' box; the game then exits by itself). Back up the saves before trying level commands.

- 2026-11-28: With the game BEHIND other windows (still on the monitor), the user's own mouse pointer passing over that part of the screen hovers the game's menu and moves the selection, so keyboard steps land on the wrong row. Park the window past the screen edge while driving menus.
- 2026-11-28: Blind Enter presses timed for a game in front walked through New game -> New campaign -> a difficulty and started a new campaign, which overwrote the save. Never press Enter without knowing the screen.
- 2026-11-24: (Redux): the game is not DPI-aware. With Windows display scaling at 175% its window (config r_win_width/height, logical pixels) is blown up 1.75x and runs off the screen. Menu-o-matiC's look (window capture) then shows the picture in the top-left part only and in the wrong place: judge clicks from a DPI-aware full-screen grab (PIL ImageGrab after SetProcessDpiAwareness(2)) instead.
- 2026-11-24: (Redux, VR mod running in the OpenXR Simulator) Menu-o-matiC press/click hang forever in focus() (AttachThreadInput/BringWindowToTop) while the simulator preview window is in front; use posted keys instead.
- 2026-11-24: (Redux) A game copy left frozen by a debugger (paused, then detached) keeps its windows, titled 'Hard Reset Redux', and cannot be killed while the debugger server lives: window measurements and posted keys by title can hit it. Pick the window of the NEWEST hr.x64.exe (postkey.py does). Do not pause the game in the ghidrust MCP debugger.

## What failed

- 2026-11-24: Main-menu clicks did nothing while the mod's controller aim (d3d9_aim.txt) was on, again (the 10-17 "aim goes quiet in menus" fix did not hold on this build). The bridge command `switch aim off`, then the click, worked first time; turn it back on once in play.

- 2026-10-17: Clicking "Resume game" while the controller aim was steering the mouse: no effect, many times.
- 2026-10-17: Clicking "Resume game" right after the main menu appeared: no effect; the same click a few seconds later worked.

- 2026-11-28: On the OpenXR Simulator, mouse clicks aimed at "Resume game" (window x 0.497, y 0.321 and 0.359; also 0.586, 0.319 from 2026-11-27) opened "New game" or did nothing. Use the arrow keys.

- 2026-11-24: (Redux, b012) A posted Escape in play was once swallowed (no pause menu, game frames kept going); a second Escape opened it. Look after Escape before pressing on.
- 2026-11-24: (Redux) Main menu with posted keys: the first Down only highlights New game, the second highlights Resume game (the highlight fades in: grab the picture a second later). Resume game loads in about 20 s and stops at "Press any key to continue": Space.
- 2026-11-24: (Redux) The menu scene has a black band across the top in the game window itself, not only in the headset view: it is the backdrop, not (or not only) the VR projection.
- 2026-11-24: (Redux) postkey.py gameshot now uses PrintWindow (PW_RENDERFULLCONTENT): the game window's own picture even when the simulator preview covers it. A plain screen grab of the window's rectangle picked up the preview window on top.

- 2026-11-24: (Redux) The menu highlight pulses: one picture can show nothing highlighted. Take three grabs a moment apart before deciding where it is. Keys posted right after "Return to main menu" can land before the main menu takes input: look, then press.
## Tool ideas
- 2026-11-24: postkey.py: a "menu" command that grabs three pictures and says which item is highlighted (brightest box), so routes can check the highlight before Enter without reading pictures by eye.

- 2026-10-17: A check that reads the mod's log to see whether play has started must read only lines written since this launch: the log keeps old runs, so an old "in play" line looks like a new one.
- 2026-10-17: VR Bench adds a new Controls line on every run, so this file fills with repeats; it should replace its own earlier line about the same thing.
- 2026-10-17: Menu-o-matiC's `click` jumps the cursor without any movement; some menus may need a small movement first (not what was wrong here, but worth a switch).
- 2026-11-24: Menu-o-matiC look/click on a DPI-unaware game under display scaling: the capture is cropped and the click fractions do not match what is on screen. A --screen-grab mode (DPI-aware desktop grab cropped to the client rect) would fix both.
- 2026-11-24: Menu-o-matiC focus(): time-limit AttachThreadInput/SetForegroundWindow (or skip AttachThreadInput when the foreground window belongs to the target process) and fall back to posted keys, instead of hanging.
- 2026-11-24: gd.py root(): lanes.conf 'gold_digger = on' (the feature switch) is read as the shelf FOLDER, so shelves land in a folder called 'on' under the current directory. Ignore on/off values there (or use a separate key for the path).
- 2026-12-07: Collector: game_dir.<project> written while the rider runs is only seen after its 600 s map reload, so the next launch still files under the program name; games.py dir could make the rider reload at once. Also its log de-duplication compares raw path text, so the same file found as ...\hrvr\hrvr.log and .../hrvr/hrvr.log may be counted twice (not yet seen in a run).
