# Mad Max (2015): what is known about driving it

Read this before launching. Full detail with confidence tags: `profiles/mad-max.json`.

## Getting to gameplay

- 2026-11-24: **Window by command line** (the exe's own help text): `MadMax.exe /windowed /widthW=1280 /heightW=720 /motionblur=0` gave a 1280x720 client window, measured. Without a settings.ini the game starts fullscreen at the desktop size. Other switches: /fullscreen /borderless /width= /height= /posteffects=b /heathaze=b /ssao=b /fxaa=b /edgefade=b.
- 2026-11-24: settings.ini keys are boost ini paths: [Display] Fullscreen WindowedWidth WindowedHeight; [Audio] Music SFX Dialog Cutscenes; [Graphics] MotionBlur HQDof Heathaze PostEffects SSAO. A main-menu click on SETTINGS did nothing; Down x3 (verify SETTINGS highlighted) then Enter worked; inside Settings the keys stopped landing after a few presses.

1. Launch through Steam. The window appears after ~5-20 s; the legal screen (logos, spinner) runs ~50-80 s.
2. **Screenshot before pressing anything at the title.** A press during a slow legal screen is swallowed.
   Title reads PRESS ANY BUTTON: Enter.
3. Main menu: RESUME GAME is highlighted (orange). **NEW GAME is directly below it: verify the highlight.** Enter.
4. ~90 s to a playable world.

## Controls that work (keyboard, scancode SendInput)

- 2026-11-27: Direct start with `/windowed /widthW=1280 /heightW=720 /motionblur=0`: the title came up within ~60 s; Enter at PRESS ANY BUTTON, then RESUME GAME was already highlighted (orange) and Enter loaded the world in under 90 s. R got Max out of the buggy onto his feet. A normal window close message ended the game in under 6 s.
- 2026-11-27: Max's world position (his feet) is readable at fixed two-step pointer chains from the exe (see the mod's notes); his whole-body box is about 2.4 m tall with margin, the eye about 1.65-1.70 m above the feet.

- W/A/S/D move; V switches the car to the cockpit camera; R enters a vehicle.
- Hold keys 250-300 ms; shorter taps can be missed.
- **Driving with the OpenXR simulator running: use a virtual pad.** W/A/S/D also move the simulator's own head, and
  the arrow keys do not drive the car. A virtual Xbox 360 pad (right trigger = throttle, left stick = steer) drives
  it and leaves the head alone. Steering hard near cliffs can roll the car onto its roof; relaunching puts it back.
- The menu's RESUME GAME can be checked without reading text: its row (y about 336 at 784x561) has orange pixels,
  the NEW GAME row below it has none.
- Numpad hotkeys need **NumLock on**, or they arrive as navigation keys.
- Settings live in `settings.ini` beside the exe (read at start; edit with the game closed, back it up first).
  Music=0, MotionBlur=0 are set. HQDof=0 does NOT remove the cockpit near blur.

## Widening the game's view (Video Mode)

Pause (Esc) -> Down x7 to CAPTURE MODE (verify) -> Enter -> R (Video Mode) -> click the CAMERA SETTINGS tab (330,106)
-> click FIELD OF VIEW (85,174) -> click the > arrow (272,189) about 45 times -> Enter (BEGIN SESSION) -> Enter
(CONTINUE). Click points are client coordinates at 784x561. In 2026-10-15 this gave 116.9 degrees; in 2026-09-08 the
same route gave about 157.

## Leaving

- Quickest clean exit: a normal window close message; the process is gone in ~2-4 s.
- Menu route: Esc, Down x3 to EXIT TO MAIN MENU (verify), Enter, Enter; then Down x7 to EXIT GAME (verify), Enter.

## Hazards

- 2026-11-27: One launch went past the title straight into LOAD GAME's autosave list with no key sent by us (the mouse pointer was resting over the menu from earlier work). On that list F = DELETE SAVE GAME. Esc backed out safely. Move the pointer off the game window before the title, and screenshot before every key there.

- The car is the save spot's starting state; nothing hostile nearby.
- Window is 784x561 client area, desktop untouched.
- **Direct start** (for headset-link tests): run `MadMax.exe` from its folder with a `steam_appid.txt` holding
  `234140` beside it (Steam running). Started through Steam's launcher, the Steam overlay loops our headset link and
  the game window went black; started directly, it did not (2026-10-15). Fixed in our build the same day, so a
  normal Steam start works again; the direct start stays useful as a control.
- 2026-11-24: OpenXR Simulator (fork v1.5.1, 2026-11-24): its preview window opens squashed (~970x120); and the MCP capture_screenshot/validate_stereo time out (they wait for screenshot_status.<id>.json, the runtime writes screenshot.bmp + screenshot_status.json). Use staging/mad-max/tools/simshot.py OUT.png --disparity (MONO / STEREO / SHIFTED BUT FLAT verdict; mono baseline b002 = 0 px +-1).
- 2026-11-24 (mmvr b013-b014): with two draws per frame, quit by first setting stereo_draws=1 in mmvr\mmvr.ini (re-read every 2 s), then the menu route; the menus crashed with two draws before b013. The +0xf28a8a crash can also hit ~45 s after launch (1 of 2 b014 launches): relaunch once.
- 2026-11-29 (Gold Digger, from the collector's run cards): a hung MadMax.exe does not go away on its own. b005's hung copy (pid 13368) stayed alive for 73 min behind every later launch on 2026-11-24, holding ~3 GB and its own VR session. After a hang, end it, and before every launch check that no MadMax.exe is left (`Get-Process MadMax -ErrorAction SilentlyContinue`).

## Tool ideas

- 2026-11-24: 2026-11-24: Move-o-matiC hold reached Mad Max's menus but not gameplay, while keybd_event(SCANCODE) after SetForegroundWindow did. Find the difference (focus timing? VK=0 in SendInput?) and add it as a key_input option.
- 2026-11-24: 2026-11-24: Move-o-matiC hold reached Mad Max's menus but not gameplay, while keybd_event(SCANCODE) after SetForegroundWindow did. Find the difference (focus timing? VK=0 in SendInput?) and add it as a key_input option.
- 2026-11-24: 2026-11-24: simshot.py (simulator picture + disparity verdict without the MCP) belongs in tools/vrbench or openxr-sim.py; and report the MCP/runtime screenshot-status mismatch to the simulator fork.
- 2026-11-24: mmvr switches are live (ini re-read every 120 frames): flip one, wait for the "switches now" log line, then simshot.py - a whole bisect in one launch. A small script that does "set key, wait for the log line, take a picture" would save the hand-written loop.

## Menus

- 2026-11-24: GOG copy (2026-11-24, C:/Workshop games/Mad Max): start MadMax.exe directly from its folder, DETACHED (PowerShell Start-Process). Started as a bash background job it dies when the shell command ends (looked like the game quitting on its own at ~75 s). Window: /windowed /widthW=1280 /heightW=720 gives a 1280x720 client on an unchanged 1920x1080 screen [measured]. Effects off on the same line: /motionblur=0 /posteffects=0 /heathaze=0 /edgefade=0. Title at ~70 s; Enter -> main menu ~8 s; RESUME GAME -> playable ~60 s.
- 2026-11-24: GOG main menu: RESUME GAME / NEW GAME / LOAD GAME / SETTINGS / CREDITS / EXIT GAME (no WBPLAY, no DLC row): EXIT GAME is Down x5, one Enter quits with no confirm (process gone in <2 s). Pause menu -> EXIT TO MAIN MENU is Down x3, Enter, Enter, ~25 s. With NO save, Enter at the title starts the new-game opening film directly. GOG writes no settings.ini; settings live in Saves/Settings.sav (binary).


## Save spot

- 2026-11-24: GOG: Documents/WB Games/Mad Max/Backup Saves/GameSave03.sav (+ Settings.sav) copied into Saves/ resumes in the car outside a camp, objective 'Scout the camp from the lookout point' (2026-11-24).


## Controls

- 2026-11-24: In GAMEPLAY, Menu-o-matiC press (tap) and Move-o-matiC hold did NOT reach the game (Esc, n=2); menus took them. What works everywhere: SetForegroundWindow, then keybd_event with KEYEVENTF_SCANCODE held 300 ms: staging/mad-max/tools/mmkeys.py (e.g. mmkeys.py esc down down down enter). The game opens NO network sockets in gameplay, so the engine's HTTP dev console is not listening in retail [measured 2026-11-24].
