# tale-of-two-wastelands: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people.

## Menus

- 2026-11-09: Main menu: Continue / New / Load / Settings / Credits / Quit on the right; TTW's own self-check shows boxes here when a requirement is missing (ShowOff, JohnnyGuitar, falloutcustom.ini).
- 2026-11-19: the main menu's background is the file textures/interface/main/main_background.dds (1920 x 1080; a 16:9 picture is stretched sideways on a 21:9 screen) and its music is Music/Special/MainTitle.mp3; the highest mod in the list that carries each one wins. The menu overhaul (MAPMO) sets the menu music volume itself (fMainTitleMusicSound in its config), over fMainMenuMusicVolume in the INI: a silent MainTitle.mp3 is what keeps the menu quiet. Quit on the main menu closes the game at once, no question.

- 2026-11-22 (It Never Gets Old VR list): the main menu's words stand in ONE ROW along the bottom. Up/Down, Left and Right (Right through the list's own plugin) walk it; Enter opens the lit word. Settings > a sub-page (Controls etc.): Esc and Tab do NOT go back and the keys only walk the page's own list; BACK sits outside it. Way out: steer the game's arrow onto BACK and click (`menu_mouse_go.py <dx> <dy>` from the bottom-right corner, look, then `--click`; on 3440x1440 dx -612, dy -63 put it on BACK). Never let a click or Enter land on DEFAULTS, just above BACK: it resets the controls.
- 2026-12-22: main menu in VR on the simulator: a box 'Turn off 360 Controller ...' (Ok) sits over the menu at first; through the live connector the box's button, then New, then Yes on 'Start a new game?' start a new game with no keys. The new game waits in a holding room with a two-button box: Start in Capital Wasteland / Start in Mojave Wasteland.
- 2026-12-22 (later): main menu through the live connector: press the controller box's Ok, wait a few seconds, then the button by its label New with NO menu named, then Yes. Naming the menu in that call right after the box crashed the game in the main menu's click handler (n=1). The loading screen stays on the menu stack the whole time on the main menu: it is not a sign of loading.

## Controls

- 2026-11-10: 2026-11-10: in VR with the pretend hands (VR Bench layer, 32-bit): Y opens the pause menu, B closes it; on the main menu A presses the highlighted Continue. With Stewie's Tweaks setting bAutoContinueGame = 1 (our own override file in a desk-test mod) the newest save loads from the start menu with no press at all.
- 2026-11-12: in VR with the pretend hands: Activate (a door, an item) is the A button on the hand that points at it, and it has to be HELD about one second; a short tap only shows the prompt. The walk stick (left, forward) and the turn stick (right) work as on a real controller.
- 2026-11-13: 2026-11-13: the console opens with the grave/tilde key (scancode 0x29) once a save has loaded; typed with SendInput scancodes at ~0.1 s per key it works (faster drops keys). player.moveto SpringvaleElementaryMapMarker puts the player outside Springvale school. Windows may refuse to bring the game to the front: an Alt tap first, then SetForegroundWindow (tools/console_type.py in the bridge repo).
- 2026-11-19: console commands that work typed into the VR game on the simulator: `tll` hides the far land AND the far water, `tws` hides all water, `set gamehour to 4` + `set timescale to 120` runs a dawn in about two minutes (put the timescale back to 30). With the pretend head tilted up 35 degrees the upper half of the eye picture is sky.
- 2026-11-19: flat main menu, keyboard by SendInput scancodes: Down moves the highlight (the first Down lights Continue; six Downs reach Quit) and Enter HELD about 0.12 s selects it. The quick Enter tap of 2026-11-09 was too short. Look at the highlight before Enter: New sits two rows under Continue.
- 2026-11-19 (later): on the Load page of the flat main menu neither Esc nor Tab (SendInput scancodes) goes back, with the list's stock menu layout as well (n=1 each); the mouse on BACK does. On the Load page Enter LOADS the lit save: never press Enter after an Esc without a look (done once by mistake; the game was closed at once, nothing was saved).
- 2026-11-20: the borderless-window add-on (OneTweak, window and render size on autodetect) stretches the flat game over the whole screen whatever iSize W / iSize H say: on a 21:9 screen a 16:9 menu picture comes out stretched. For a true 16:9 window set WindowWidth/Height and RenderWidth/Height (and WindowPosX/Y) in OneTweak.ini with the game closed, iSize the same; put both back after. `[verified-live 2026-11-20, n=1]`
- 2026-11-20: the main menu draws the game's own mouse arrow in the middle of the screen and reads the mouse as relative moves: about 40 relative moves of 120,120 (SendInput, game in front) park it in the bottom-right corner, out of a picture, and light no menu word. Six Downs then held Enter still quits afterwards (n=2).
- 2026-11-20: after a desk run on the OpenXR Simulator left running (--stay), switching the VR Bench hands off makes the game show 'The Xbox 360 Controller has been disconnected ... Ok'; the game does not close behind it (a polite close waited over 2 minutes). Enter (its only button) and it closes in seconds. `[verified-live, n=1]`
- 2026-11-20: the flat game's Print Screen picture goes where SScreenShotBaseName ([Display], Fallout.ini and FalloutPrefs.ini of the profile) points; a full path with a folder works (the folder must exist). The counter iScreenShotIndex is per profile, so give each profile its own name in the base name, or two profiles overwrite each other's numbers in one folder. `[verified-live, n=1]`
- 2026-11-20: Save 4 does not always load to the same view in flat desk runs when someone moves the mouse during the run; with nobody touching the mouse it did, run after run (n=6). A desk check that compares pictures should find the view's shift first.
- 2026-11-20: the idle third-person 'vanity' camera that swings round after standing still is switched off by bDisableAutoVanityMode=1 in [General] of the profile's Fallout.ini (the name is in the game program; not in Stewie's Tweaks). Checked over a 6-minute run standing still: first person throughout. `[verified-live, n=1]`
- 2026-11-20: a clean 24-hour timelapse from one spot: console tgm, tcai, set timescale to 240 (one game day in 6 minutes), then tm (HUD off, typed last so the console is shut); afterwards tm and set timescale to 30, and do not save. A named save first (save <name>) gives the second run the same spot and hour.
- 2026-11-20: `set timescale to 1` from the console crashes this list a few seconds later (Stewie's Tweaks' low-actor update, the same call trace twice); 240 and 30 are fine. `[verified-live, n=2]`
- 2026-11-20: when the game crashes while console lines are being typed, keys sent with SendInput go to whatever window comes to the front: check the game is in front before EVERY key (console_type.py does since).
- 2026-11-20: JIP script-runner files (Data/NVSE/Plugins/Scripts/ln_*.txt, every load and new game): a variable named like an existing form ('rC') stops the whole file ('Form with that Editor ID already exists', in nvse.log); an inline function in brackets is capped at 512 characters, so longer ones go in Data/NVSE/user_defined_functions/<folder>/<name>.gek and are registered with SetGameMainLoopCallback (CompileScript "<folder>\<name>.gek") 1 30 1. GetClimateTraitNumeric <climate> 0..3 gives sunrise begin/end and sunset begin/end in MINUTES (5:00 = 300).
- 2026-11-20: water placement: the near water's tiles are one cell each from their own corner (local 0..4096) and are placed by WATER001.vso, the far water by WATER000.vso; a 1-pixel gap where they meet shows the lake bed as a dark line. Clip w in the water's vertex shaders is in game units but is depth straight ahead (about 0.57 of the distance at the edge of an ultrawide view).
- 2026-11-21: the main menu's own mouse arrow ignores SetCursorPos (Windows' cursor moves, the game's does not); only relative moves (mouse_event / SendInput MOVE) move it. A screen grab (BitBlt of the screen) with the game in front changes after a key; with another window in front the game stops redrawing and every grab is the same frame. `[verified-live, n=1]`
- 2026-11-21: a JIP main loop callback in mode 2 (SetGameMainLoopCallback ... 1 1 2, registered from a gr_ script-runner file) runs every frame on the main menu before any save is loaded. The main menu's list items are numbered from the bottom: lb_item_hotrect:0 is Quit, the highest number is Continue. A script variable named 'fW' does not compile ('Invalid variable name', jip_ln_nvse.log): give every variable a long, unique prefix. `[verified-live, n=1]`
- 2026-11-21: menu keys made by a script (xNVSE TapKey, HoldKey for 6 frames) are seen by IsKeyPressed but never move a menu's highlight; only real key presses (SendInput scancodes from outside) do. `[verified-live, n=3 runs]` A menu list finds its chosen item by the item's y (Vanilla UI Plus: highlighted = y equals the list's _highlight_y) and Up/Down step by y: items placed side by side must each keep a different y, or all count as chosen at once. `[verified-live, n=1]`
- 2026-11-21: the saves folder (Documents/My Games/FalloutNV/Saves) is shared by every list; a profile can be given its own subfolder with SLocalSavePath=Saves\<name>\ in its Fallout.ini and FalloutPrefs.ini ([General]). A save names its plugins: renaming a plugin makes the game say "This save relies on content that is no longer present" (Yes/No box; No = back to the menu, nothing loaded). `[verified-live, n=1]`
- 2026-12-22: level-up and SPECIAL screens can be worked through the live connector by clicking the row's right arrow and the Continue / Done button; rows of the SPECIAL screen and the main menu share one name, so a click by name hits the FIRST row (Luck; on the main menu Quit): use the button's label instead. The level-up counter text lags one click behind.

## Save spot

- 2026-11-12: the rung-1 test save stands inside Springvale Elementary School beside its double door, which is on the left (90 degrees). Pointing the right hand at it and holding A for a second loads the Capital Wasteland outside in about 10 s. The game writes an autosave on the way: put the save folder back after a run (the desk check does it by itself with --outside).
- 2026-11-13: 2026-11-13: the auto-load (Stewie's bAutoContinueGame) takes the NEWEST save; a person's own later save then wins. Desk runs must make the test save newest for the run and put its date back (rung_simcheck --save).
- 2026-11-19: 'Save 4' (The Capital Wasteland, on the rock above the lake) is the look-out for picture faults: the water is at about x 150-510, y 280-360 of the simulator's 569x604 left-eye picture with the head straight. A desk run left running (`--stay`) keeps the test save's date bumped: put it back afterwards (the file's creation date is the real one).

## Hazards

- 2026-11-10: 2026-11-10: never name this game's window to a tool by the word 'Fallout' alone: a chat program open on a thread titled 'Fallout 3/NV VR ...' matched first, a picture of IT was taken and the quit keys were nearly typed into it (nothing was sent). The game's window belongs to FalloutNV.exe; check the program behind a window before using it. While an add-on has a box up, the game's main window is that box (title 'New Vegas Tick Fix', 'Stewie Tweaks', 'Fatal Error: Missing NVSE Plugin').
- 2026-11-10: 2026-11-10 (later): from Lanes 0.106.2 every Menu-o-matiC / Move-o-matiC / State-o-matiC command takes --exe FalloutNV.exe (and a route file may carry "exe"); with it a window of another program is refused. Every route recorded for this game must carry it. The home PC has 0.106.2 since 2026-11-10 (after a restart of the session); not yet run against the real game.
- 2026-11-10: 2026-11-10: the game opens its pause menu when its window is not in front (the OpenXR Simulator's window takes the front); bNoAltTabPause = 1 and bNoPipboyOnAltTab = 1 in Stewie's Tweaks stop that. Never start the next run before the last FalloutNV.exe has gone: two copies ran once and neither answered a polite close for over a minute.
- 2026-11-12: after a polite close the game can take over a minute to go; wait until no FalloutNV.exe and no Mod Organizer is left before the next start. One start in nine today crashed 5 s in (rung 5, an error in the C runtime) and passed on the next try.
- 2026-11-13: 2026-11-13: in an OpenXR Simulator run the simulator reads W/A/S/D/Q/E/I/J/K/L (and its own view keys) off the keyboard while the game's window is in front (input_polling 'app'): typing into the game's console moved the pretend head and changed the preview. Set input_polling to 'preview' in the simulator's settings.json (game closed) for a run that types, and back after. The simulator's preview window is in the game's own program: check the WINDOW, not only the program, before typing.
- 2026-11-13: 2026-11-13: after a crashed start Steam's overlay starter (x64launcher.exe) can stay up with no window; Mod Organizer then never closes and the next run never starts. Only /F ends it (harmless once the game is gone).
- 2026-11-19: the VR mod re-writes 33 graphics settings into the game every frame (water reflections, ripples and depth haze off among them), so setting them from the console or the INI does nothing.
- 2026-11-19: the leftmost ~40 pixels of the simulator's eye picture show a stale strip of an older frame: crop it off before measuring anything.
- 2026-11-19: the game's lists cut off whatever hangs outside their box (clipwindow): a font whose letters sit lower in the row loses the bottom of the last word. A font's two placing numbers in its .fnt (the line height at the start and each letter's 'top above the line') move a line of text up when raised.
- 2026-12-22: picking the Capital Wasteland start plays the opening film: the game's main loop stands still while it plays (the connector gets no answer for minutes; its hang read names the film player). Wait it out or skip it with a real key; do not take it for a freeze.
- 2026-12-22 (later): quitting from play on the simulator (the console's quit) freezes the game for good inside the VR mod's own code; a force-close is the only way out. Nothing is saved by it.

## What failed

- 2026-11-09: 2026-11-09, main menu (Begin Again debug profile, OneTweak borderless 3440x1440): a Menu-o-matiC click does not move the game's own cursor; Down (SendInput) moves the highlight; Enter and E (SendInput) do NOT select. Untried: key_input post/both, a held key, the mouse moved over the item then clicked.
- 2026-11-10: 2026-11-10: the main menu ignores a WM_CLOSE to its window. A polite 'taskkill /IM FalloutNV.exe' (no /F) closes it.
- 2026-11-10: 2026-11-10: in the OpenXR Simulator the VR mod (TTWVR 1.0.0) shows its menus but never refreshes the 3D world: after a save loads the picture stays on the save's frame or black, and head, sticks and hands change nothing. Upscaler off, smaller eye size, game window in front, Continue by hand: no change. The headset run's log has a '[camtrack] ... the body is solved from the headset and the controllers' line that never appears in the simulator.
- 2026-11-11: a polite 'taskkill /IM FalloutNV.exe' also sends the close message to the OpenXR Simulator's preview window (it lives in the game's process): the simulator stops the session, the VR mod logs 'the headset's session is gone' and connects again, and the game can take 40 s more to close. Measure everything before asking the game to close.
- 2026-11-11: in the simulator the VR mod's pictures follow the head but are black in the world. Suspect: Virtual Desktop's body memory (VirtualDesktop.BodyState) exists, empty, whenever the Virtual Desktop Streamer runs, and the mod then skips its own body solver. Not yet tested with the Streamer quit.
- 2026-11-12: the frozen 3D world of 2026-11-10 / 11 in the OpenXR Simulator is explained and stepped around. With DLSS on, the VR mod has its helper program draw each eye straight into the headset runtime's own pictures through an old-style shared handle; the simulator's pictures are plain, so the mod silently repeated the previous picture. Our own desk-test add-on makes those pictures shareable (old kind, flag 0x2; the newer kind 0x802 does not work) and also answers "no Virtual Desktop body memory", so the Virtual Desktop Streamer may keep running. With it the eye is live at 90 a second.
- 2026-11-13: 2026-11-13: TTWVR 1.0.0's command file NVVR-cmd.txt beside TTWVR.log (direct write and rename) was never taken by the running game in the simulator, n=2, though the DLL has the code.
- 2026-11-19: Enter on the flat main menu worked on every fresh start with the game in front all along, and failed several times after the game's window had lost the front to another window and got it back (arrows still worked) `[hypothesis: the focus change, not tested apart]`. The polite close request is the fallback.

## Tool ideas

- 2026-11-10: 2026-11-10: Menu-o-matiC should take a program name beside a window title (and refuse a window whose program is not the game's): the title-only match is what picked the chat window.
- 2026-11-10: 2026-11-10: the VR Bench tool's own screenshot command gets no picture from this simulator version (the simulator's own screenshot tool does); a desk run should wait for the old game process to be gone before starting the next.
- 2026-11-12: TTWVR 1.0.0's weapon, Pip-Boy and pick-up controls are not written anywhere we found (its DLL names holsters on the "L shoulder" / "R shoulder", a wrist Pip-Boy ("SavedWristBoy", bPipboyVR) and a hand grab (bHandGrab), nothing about buttons). In the simulator, the right hand at the right shoulder + RG held 1 s brought nothing into the hand (rung 1's save). Asked Tefa for the buttons; the desk check's weapon / Pip-Boy / pick-up steps wait for that.
- 2026-11-12: the desk check (ba-ttr-vr-bridge `tools/rung_simcheck.py`) needs the VR Bench hands ON for FalloutNV.exe, or the pause press and the walk do nothing while every other step passes; it now switches them on itself.
- 2026-11-12 (later): TTWVR's own controls, in short (the author's pinned notes, via Tefa): weapons are held with a GRIP, drawn from either shoulder (holsters on both hips and both shoulders); attack = trigger; A / X = activate (the pointing hand); B = VATS; Y = pause; right stick down / up = sneak / jump; grip = grab items; the Wrist-Boy (Pip-Boy on the left wrist): right trigger near it = on / off, left trigger near it = the paused Pip-Boy, hold left trigger near it = flashlight. Height: hold both arms straight out and hold both triggers.
- 2026-11-12, simulator, rung 1's save, VR Bench hands: right hand at the right shoulder (room 0.18, 1.48, +0.08 with the head at 0, 1.70, 0), RG held, brought forward still held = a pistol in the right hand `[verified-live, n=1]`. With the hand at yaw 40 / pitch 70 the pistol points ahead (at pitch 0 it points at the floor). Firing (RT with RG held) showed no flash or mark in the pictures (save without ammo? not established). RT with the right hand at the left wrist (left hand at -0.12, 1.40, -0.35, not turned) showed no Wrist-Boy screen: the wrist probably has to face the eyes.
- 2026-11-12 (Tefa): in rung 1's save the 10mm pistol's spare ammo sits on the LEFT CHEST; the pistol is probably empty, so firing needs a magazine from there first.
- 2026-11-12 (simulator, rung 1): reload-and-fire NOT shown yet. Tried: LG at the left chest (room -0.12, 1.42, -0.06; Tefa: "LG on the left chest grabs the ammo"), the hand under the pistol and let go (4 spots), the rack with LT on the slide pulled back 7 cm (3 spots; Tefa: "LT racks it i think"), then RT: no change in the pictures above the still-to-still noise. Two blind spots: the left Pip-Boy forearm hides the left hand from the eye, and the drawn arm does not reach far-out hand positions; and a shot has no picture signal we can catch reliably. Next time: a "did it fire" signal first (the console's item count of 10mm rounds, or turn the head down so the hand is seen), then the reload spots.
- 2026-11-12 (Tefa): the magazine goes in at the BOTTOM OF THE GRIP, like a real pistol; the slide still needs PULLING BACK (LT on it, then pull) `[reported]`.
- 2026-11-19: the simulator's eye picture is only 569 pixels wide: too small to judge smear on bushes; a full-size capture would let the desk see what Tefa sees. A console tool that can READ the game's answer (e.g. the game hour) would save guessing.
- 2026-11-19 (later): a bigger eye picture IS possible: the simulator's capture photographs its preview window, so window_width 3400, window_height 1400, zoom_scale 2.6 in its settings (game closed; put them back after) gives 1468 x 1209 per eye. A shrunken 8-bit picture shows one-level bands for any gentle fade: judge rings and noise only at full size.
- 2026-11-19 (later still): the game's final brightness step is the shader ISHDRBLENDINSHADER (three variants); a replacement .pso in Shaders/Loose of a mod placed above the others is taken by Shader Loader, and a change there shows in the VR picture after the upscaler (a dither added there cured the sky's rings on the simulator).
- 2026-11-19: a loudness reading of what the PC plays (silent / sounding, with the game closed first as the control) settles 'is the menu music off' without ears; State-o-matiC has no sound sign yet. A recorded 'quit from the main menu' route (six Downs, check, held Enter) is still to be made in Menu-o-matiC, whose key presses may be too short for this game.
- 2026-12-22: for State-o-matiC: after New + Yes the game window stayed black for two minutes while the game ran in the holding cell (frames counting up, a start box probably waiting). A black window with a live frame counter is 'a box or a black room', not 'frozen': read the menus through the connector before judging. Also: a main menu always reports 'loading' on this game.

## 2026-11-25: launched and run OFF the screen (flat list, profile "rung-05 interface flat", PC1)

`[verified-live 2026-11-25, n=1 run]`: watchers started before Mod Organizer moved Mod Organizer's windows (13 s) and
the game's window (26 s) past the left edge of all screens (SetWindowPos, no activate, not minimized) and handed the
front back once. With **bAlwaysActive=1** added at the top of [General] in the profile's Fallout.ini (backup
`fallout.ini.bak-2026-11-25-alwaysactive` beside it) the game keeps drawing while not in front (clouds moved between
grabs; before, with another window in front, it stopped redrawing). PrintWindow (PW_RENDERFULLCONTENT) gives the real
picture (3440x1440, the borderless add-on's size). A pretend Xbox pad (ViGEm, kept plugged in for the whole run) moves
the main menu's highlight from behind (the first Right lit CONTINUE, the next NEW; Left back) and A on CONTINUE loaded
the newest save. **In play the pad's sticks did almost nothing from behind** (4 s of full right stick: picture change
0.7, the clouds alone give about 0.5); the control with the game given the focus could not be made (Windows refused the
focus), and this profile has no bGamepadEnable line, so it is open whether the pad is off for play in this list or the
game ignores it while not in front. The window close (WM_CLOSE by message) in play ended the game within seconds,
nothing saved; Mod Organizer closed by itself after it.

## 2026-12-27: a desk start that works (VR on the OpenXR Simulator, about a minute to play)

`[verified-live 2026-12-27, n=8 starts]` unless said otherwise.
- Order: VR Bench on for FalloutNV.exe, XR_RUNTIME_JSON set to the simulator's 32-bit file, then Mod Organizer with the test profile and its
  `moshortcut://` for the game. The newest save loads by itself; the live connector's "wait until loaded" returns after 40 to 60 s.
- Start the list's `tools/desk_windows.ps1` beside it: the flat window is black and as big as the monitor; the script keeps it small at the back.
- Quiet spot for measuring: Capital Wasteland, player at (-11700, -16000, 13400), noon, god mode: two leafy trees and two pines in view, no enemies met.
- **Never spawn a tree** through the connector (n=1, crashed at once); walk to one that is there already.
- **Judge speed by the time the main thread works, not by the frame counter:** the simulator holds everything at 90. Connector: the sampling
  profile, minus the samples that wait. One start in three read far too high: two starts at least for a number that decides something.
- Never measure while another game runs in another window: both fall to about 30 frames a second.
- The first picture after a start can be black while the headset picture is live: take a second one.
- The console's quit is never clean here: seven times out of eight the game was gone in 6 s but by crashing on its way out (a crash log
  and a dump each time, in the memory clean-up; known from 2026-12-22), once it froze: wait half a minute, then force-close. Nothing is
  saved either way, so a crash log dated at the quit is not a new crash.

## 2026-12-27 evening: levelling, saving and hits through the live connector

`[verified-live 2026-12-27, n=2 starts]` unless said otherwise.
- **Save and load:** the console command refuses `save` and `load`; use the connector's test-save tool. Its save says "failed" after a minute although the game wrote it: the game
  writes into its own Saves folder under the profile's name, the tool looks in the profile's `saves` folder. Copy the `.fos` AND the `.nvse` across, then its load works. It refuses while a menu is open,
  and its load waits for ever while a screen pops up after the load: close the screen and it answers.
- **Level up:** `player.AdvLevel` opens the level-up page at once. Close it by the connector's "close" when the points do not matter.
- **Points by hand:** skill row `LUM_SkillList/<Skill>/LUM_Template_RightArrow`, then `LUM_ButtonRect/LUM_ContinueButton`; SPECIAL screen `CGM_ItemList/CGM_Attribute/CGM_Template_RightArrow`,
  `CGM_ButtonRect/CGM_DoneButton`. With rows of the same name the click takes the first (Unarmed, Luck). A perk is found by its text.
- A perk given by console while the level-up page is open does not change that page's list.
- **Hits on order:** `<ref>.FireWeapon <weapon>` on a restrained actor shoots at once, grenades too (`WeapGrenadeFrag`, `WeapGrenadePlasma`); a raider told to throw did not in 15 s.
- An armor's full condition: `GetHealth <armor's editor id>` as an expression; big numbers come back rounded, so ask for one or two at a time.
- Test jumps: one cell at a time is safe, two at once crash the VR mod. Places to jump to by name: Jacobstown, Goodsprings, RobberCamp, Campground01, HiddenValley, OasisTrees. A fresh jump in the flat
  profile brings 12 add-on messages first.
- `TogglePipBoyLight 1` did not switch the light on (n=1).

## 2027-01-02: speed, the horizon, and looking round (TTWVR 1.3.2h3)

`[verified-live 2027-01-02, n=2 starts]` unless said otherwise.
- **Look which processor core the game's own thread is on before believing a slow reading.** TTWVR 1.3.2h3 gives that thread one core for itself (its log: `[cores] ... on core N`);
  on an Intel processor with fast and slow cores it took a slow one. Heaviest known spot (Point Lookout, RobberCamp): 81 to 82 pictures a second there, 90.7 on a fast one, switched live.
- Readings at RobberCamp also fall while enemies fight: 49 to 72 in the first minute, 81 and 82 later in the same start. Switch combat off (`tcai`) and wait a minute.
- The far mountains of the Mojave: seen from the ground at `GoodspringsCemeteryMapMarker` (`player.moveto`) they close the horizon all round. From 120 m up in the air the same
  mountains show gaps and floating pieces: they are made to be seen from the ground. Do not judge them from a flying camera.
- Looking round without turning the player: the simulator's head command in eight steps of 45 degrees, one picture each, pasted into one sheet.
- What moves in a still view: eight pictures 0.35 s apart, the mean difference per part of the picture. Near tree 7.5, near grass 3.0, a tin plate 0.2 (grey levels of 255).
- **Leaving RobberCamp by `coc` can crash TTWVR 1.3.2h3** (TTWVR.dll+0x34C0D7, 4 of 34 trips to Goodsprings): its list of nearby people is up to five pictures old. 0 of 41 with the
  small add-on `ngo_fresh_list.dll` of the it-never-gets-old-vr repo. Without it: leave from a quiet place.
- Something to blow up: the truck wreck in Goodsprings, 00120E8C. Stand at -71635, 1335, 8400, angle 60; `placeatme 0005F9CD 1` on the truck is a missile's blast.
- A frozen game still counts as running: ask it something (`GetPos X`) or look for a new `TTWVR-hang-*.dmp`.
