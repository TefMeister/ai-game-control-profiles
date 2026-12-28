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
- 2026-12-28: the world is up about 3 minutes after the launch (title about 40 s, then the load). Getting out of the buggy: R, with the game in front; the press is often lost the first time, so check and press again. A key sent to the window in the background does nothing, and Y, B or X on a pretend Xbox pad (short or held 1.6 s) did not get Max out either.

## Controls that work (keyboard, scancode SendInput)
- 2026-12-28, pad on foot: **LB held = aim, Max draws the shotgun into his right hand** (about 0.6 s); X = punch; B = quick draw / dodge (a shot can follow, it
  costs a shell); LT held = fighting stance, he turns on the spot; Y held = get out of the car. All of it worked with the game behind other windows.
- 2026-12-28, more of the pad on foot: **D-pad down = binoculars** (they come up in his right hand, then the zoomed view; again D-pad down puts them away);
  D-pad up = the canteen's icon only (health was full); A held with the stick = sprint; RB = a kick; left stick click = the region's info panel; right stick
  click and A alone = nothing seen. No crouch button found. Getting in from the save spot in first person: look about 95 degrees left, then steps of 0.13 s until the prompt "[HOLD] ENTER VEHICLE" shows (a dark round button at 43 % across, 92 % down); a longer step glides past the spot and Y then does nothing. Hold Y 1.8 s.
- 2026-12-28: **the VR mod's own test pad** (`tools/testpad.py` in the mod's source, shared memory `madmax_vr_test_pad`) gives the sticks and buttons to the
  game alone. Use it instead of a Windows-wide pretend pad: that one is heard by every program, and a terminal in front opened three empty tabs from its
  presses the same day.
- 2026-12-17: **Route `title-to-on-foot.json`** (Menu-o-matiC `run`): waits for PRESS ANY BUTTON, Enter, waits for RESUME GAME highlighted, 2 s pause (an Enter straight away was swallowed once), Enter, 80 s for the world (60 s was too short once: the R was lost and Max stayed in the buggy), R out of the buggy, 4 s, NUMPAD6 (the VR mod's 3D). Two full replays reached the world.
- 2026-12-17: **Do not use x64dbg hardware breakpoints on Mad Max**: attaching worked, but the first hardware write breakpoint ended the game (STATUS_SINGLE_STEP not handled). Reading and writing its memory from outside (ReadProcessMemory / WriteProcessMemory) is fine.
- 2026-12-17: Walking with VR Bench: its left stick (input.json, `stick` on the left hand) walks Max through the VR mod's pad (Max walked about 25 m in 10 s); keyboard W/A/S/D would also move the simulator's head.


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
- 2026-12-28 (corrects two lines of the same day): **the game takes the pad only while its window is the active one**; with
  another window in front the sticks, triggers and buttons do nothing. The active game also takes every mouse movement, wherever
  the pointer is. The VR mod since build 19 lifts both: the pad always works, the desktop's mouse and keyboard only count in front.
- **Pad:** A = title and menu select; **hold Y (about 1.6 s)** = into the car while FACING the door (the prompt shows), and out of it;
  right trigger = throttle, left trigger = brake; right stick turns the camera on foot, in the parked and in the moving car (a half
  turn in about 1.8 s).
- **Start without touching the desktop:** `title-to-seated-by-pad.json`, with the pretend pad plugged in first (`backstage.py pad serve`;
  the route does that itself only when it starts the game too). Never press R by keyboard: it brings the game in front and leaves it there.
  Its `title` picture only sometimes matches (the title's background changes from start to start; stuck twice on 2026-12-28). What always
  worked (10 starts): from about 35 s after the launch press A every 3 s until the car is there; RESUME GAME stands first, and A is
  harmless while it loads.
- **Only the first pad counts.** A second pretend pad is number two and the game ignores it: unplug the one used for the start first.
- **The buggy is right-hand drive:** the prompt to get in shows only at the driver's door (the side where Max gets out), with his body
  facing the car; looking at it is not enough, and the passenger's door does nothing.

## Widening the game's view (Video Mode)

Pause (Esc) -> Down x7 to CAPTURE MODE (verify) -> Enter -> R (Video Mode) -> click the CAMERA SETTINGS tab (330,106)
-> click FIELD OF VIEW (85,174) -> click the > arrow (272,189) about 45 times -> Enter (BEGIN SESSION) -> Enter
(CONTINUE). Click points are client coordinates at 784x561. In 2026-10-15 this gave 116.9 degrees; in 2026-09-08 the
same route gave about 157.
- 2026-12-28: without any menu: `dropzone/global/global_cameras.blo` beside the exe is loaded in place of the game's own camera list (each camera has a `fov`, degrees up and down). The same file straight in `dropzone/` is ignored. It decides the view while driving; on foot the camera-shake clips (`animations/cameras/sk999/sk999_cmbt_shake_*.ban`) carry an angle of their own that wins.
- 2026-12-28: a camera set wider than 90 degrees up and down shows 180 minus that angle while the game glides to the next camera (130 becomes 50): set the
  `time` of the `CCameraTransition` records to 0 in the same file and it cuts instead. Camera clips (`dropzone/animations/cameras/sk999/<name>.ban`) work the same way.
- 2026-12-28: D-pad down opens AND closes the binoculars (B does not close them); up, left and right do nothing at the save spot.

## Leaving

- Quickest clean exit: a normal window close message; the process is gone in ~2-4 s.
- Menu route: Esc, Down x3 to EXIT TO MAIN MENU (verify), Enter, Enter; then Down x7 to EXIT GAME (verify), Enter.
- 2026-12-28: the first window close is sometimes not taken while the world is still loading; a second one a few seconds later was (3 times). The same once in play: ask again every few seconds until the process is gone.

## Hazards

- 2026-11-27: One launch went past the title straight into LOAD GAME's autosave list with no key sent by us (the mouse pointer was resting over the menu from earlier work). On that list F = DELETE SAVE GAME. Esc backed out safely. Move the pointer off the game window before the title, and screenshot before every key there.

- The car is the save spot's starting state; nothing hostile nearby.
- **A cliff about 280 m north-east of the save spot** (near -2700, 6815), with deadly gas below: driving blind for 15 s from the start ended
  in GAME OVER there (2026-12-28). CONTINUE (A) puts Max back in the car at the save spot. A drive script should brake when the car is
  more than about 170 m out or loses 4 m of height in half a second, and back up when it stands still: wrecks and a fence stand near the start.
- Window is 784x561 client area, desktop untouched.
- **Direct start** (for headset-link tests): run `MadMax.exe` from its folder with a `steam_appid.txt` holding
  `234140` beside it (Steam running). Started through Steam's launcher, the Steam overlay loops our headset link and
  the game window went black; started directly, it did not (2026-10-15). Fixed in our build the same day, so a
  normal Steam start works again; the direct start stays useful as a control.
- 2026-12-05: with the VR mod's pad switch on, the motion controllers are the game's Xbox pad (Darkness layout): A passes the title and selects, the menu button held = START (pause), Quest X = B (back). A normal window close (WM_CLOSE) quits the game cleanly in a few seconds.

## Tool ideas

- 2026-12-17: a `memdiff` helper (snapshot all writable memory, narrow by changed / unchanged, correlate with a number from a log) was written by hand for this game's camera; worth a home among the tools if a second game needs it.
