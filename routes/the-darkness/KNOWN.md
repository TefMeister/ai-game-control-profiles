# The Darkness (2007, Xbox 360, run as a PC recompilation): what is known about driving it

Read this before launching. The game reads only an Xbox pad; keyboard and mouse do nothing in it.

## Getting to the main menu (dev PC, 2026-10-23)

1. Start the program from its own folder (the game data sits beside it). It opens a 1280 x 720 window.
2. Logos and intro films first; a black screen while it loads (about 50 s in on a slow PC); the title screen
   (THE DARKNESS, PRESS START) about 60-90 s after launch. Presses before the title are lost.
3. Title: START. A save notice follows ("When this icon is displayed..."): A on OK.
4. Main menu: CONTINUE / NEW GAME / CHECKPOINTS / MULTIPLAYER / OPTIONS / EXTRA CONTENT, CONTINUE highlighted.
   With a save present, A on CONTINUE loads it. NEW GAME asks to delete the saves: do not confirm it.
5. About 4 s between presses is safe. A press while a screen is still fading in can be ignored: look, then retry.
6. Left idle on the main menu for about 90 s, the attract trailer starts playing.

## Input that works

- A virtual pad that exists for the whole life of the game. A pad that disappears mid-run (its program exits)
  pauses the game.
- A tap held for about 150 ms registers on every menu screen seen so far.

## Leaving

- Closing the window (the close button, or a WM_CLOSE message) shuts it down cleanly within about 1 s.

## Hazards

- The game runs on while another window is in front; nothing pauses it.

## Learned 2026-10-24 (faster PC, driven from inside the engine)

- On a fast PC the title screen comes up about 48-51 s after launch and stays until about 89 s, then the attract
  trailer plays. The intro films are colourful, so "many colours on screen" is NOT a title test; comparing against
  a saved title picture is.
- Recognising the save notice and the main menu by picture is unreliable: their background drifts and glows.
  What works unattended: START once on the title, then A every ~4.5 s. A is safe on every screen on the way (OK on
  the save notice, CONTINUE on the main menu, nothing harmful in the films); stop pressing once the level is running.
- CONTINUE from the main menu reaches the opening car scene about 25 s after the title.
- In a build with the developer-menu unlock, X on the main menu opens the developer menu (Load Scriptlayer, Zones,
  Soakmode, Unlock all, CUSTOMIZE CONTROLS, CCTest); B goes back. Y does nothing there. Unlock all opens EXTRA
  CONTENT with everything available. Zones is an empty list.

## Learned 2026-10-28 (the OpenXR Simulator, no headset)

- Head poses: the simulator's own set_head_pose tool; one engine frame through the bridge per pose is enough in the
  opening car scene, which stands still.
- Controllers: the simulator has no tool for them, but it reads a command file `controller_pose_command.json` in its
  exchange folder (beside `head_pose_command.json`): `{"hand": 0 or 1 (left, right), "posX", "posY", "posZ" in
  metres, "yaw", "pitch" in radians, "trigger", "buttonA"}`. Write it to a temporary name, then rename it into place;
  the simulator deletes it once read (within about 50 ms while a game runs). Write it only while a game runs, or it
  waits and teleports the next session's controller.
- ⚠️ posY is measured FROM HEAD HEIGHT, not from the floor: with the head at 1.70 m, posY 1.55 came back from the
  runtime as 3.25. "15 cm below the eyes, 61 cm ahead, 20 cm right" is posX 0.20, posY -0.15, posZ -0.61.
  posX and posZ were not separately checked against a moved head (the head stood at x 0, z 0).
- Both controllers then report as tracked (orientation and position) with the khr/oculus/index/vive/motion bindings.

### Tool ideas
- 2026-10-28: give the simulator's MCP server a set_controller_pose tool that writes this file (same guard as its
  head tool: refuse when no game runs), so no session has to hand-write it.

## Learned 2026-10-29

- A save exists now: the route "START on the title, then A until a level camera" lands on CONTINUE and loads it,
  in play at about 85 s (three runs). Gameplay, not the car scene, so the picture is never quite still (idle sway):
  picture-difference tests need a hand big in view, or numbers instead of pictures.
- The simulator's controller command takes a trigger value; a trigger of 1, then 0, reaches the game as a trigger pull
  through the controller-pad path.

## Learned 2026-11-04 (the VR build on the OpenXR Simulator, home PC)

- **The VR build (DK_XR=1) ignores a plain virtual XInput pad**: its bridge pad driver takes the buttons from the OpenXR
  controllers instead. Drive it with the VR Bench layer: the **menu button held about 1.2 s = START** on the title, then
  A every 4.5 s (CONTINUE, the save notice) reaches gameplay about 90 s after launch. The layer must be switched on for
  the program before the launch (`vrbench.py start <full path to the exe>`; a bare name is refused).
- A launch script for the simulator sits beside the headset ones in the build folder (`dk_vr_sim_hands.ps1`): the same
  settings with the runtime pointed at the simulator; the headset scripts clear that setting.
- The simulator reports 90 frames a second on the title and 74-90 in gameplay with the 1280 x 720 per-eye picture.
- The game's log floods at about 1,200 lines a second in VR (failed draws, empty resolves, our own projection probe) and
  rotates every 20-30 s: read the counters you need within a minute, or let the collector keep the files.

## Learned 2026-11-05

- The VR build (DK_XR=1) on the simulator takes about 10 s to close on the window's close message (the flat build about 1 s): wait before calling it stuck.
- dk_sim_drive.py (the game repo's build-scripts) reaches gameplay with VR Bench switched on for the exe first (`vrbench.py start <full exe path>`), then `vrbench.py stop` afterwards.

## Learned 2026-11-06

- The game's auto exposure overshoots in this port: with it on (engine+656 bit 0 = 1, the game's own value) the picture
  blows out to about 83 % white and pumps; off it sits at about 31 %, steady. VR builds from b014 switch it with the
  bridge var `fx.exposure` (DK_VR_EXPOSURE at launch, 0 = off).
- `dk_sim_drive.py` takes the build folder as its first argument; pass it whenever the build to test is not the
  installed one (a hand-edited path once launched the installed build instead).
- A run writes its log to the `logs/` folder of the build folder it was started from.
- Tool idea (2026-11-06): the drive script could read the bridge until a level camera exists instead of fixed waits.

## Learned 2026-11-10 (measuring the frame rate with nobody in a headset)

- In a level, under the pretend headset, the game does not answer a polite close (the window's close message or a
  plain taskkill): after ~24 s only ending the process works. The menus close cleanly. Before starting another copy,
  check that no copy is left: twice a second one was started beside the first and both readings were spoiled.
- Seven presses of A, 4.5 s apart, after START reach the alley (the level after CONTINUE) on the pretend headset; the
  frame rate there settles within 30 s.
- The game's log says how it is drawing: "Resolve region is empty" and "Failed in backend" lines mean the picture is
  being drawn in strips (the console's anti-aliasing is on); none at all means one pass a frame.
- Finding what the port's threads do without a debugger (2026-11-10): `dk_threads.py` in the mod's repo samples the
  busiest threads; with the linker's map of the same build it names the game function. A thread at 100 % of a core can
  be almost all waiting: here the drawing thread was 80 % inside the console library's "wait for the graphics chip" loop.
- Nsight's GPU trace can start the port itself (it is a plain program; settings go in as `env_pairs`), but it needs the
  NVIDIA Control Panel's "GPU performance counters for all users" switched on, and its output folder to exist already.
- The same build reads 72 to 76 game frames a second in the alley from run to run: differences under ~5 mean nothing.

## Learned 2026-11-10 (tracing the graphics card with nobody at the PC)

- A graphics-card trace tool (NVIDIA Nsight GPU Trace) can start the game itself with the VR settings and take its
  trace 115 s after launch; the usual presses (menu held = START, then A every 4.5 s, seven times) sent at the same
  moment from a second script land in the alley at about 95 s. The trace tool ends the game when it has written its file.
- The trace tool needs "allow access to the GPU performance counters" in the NVIDIA Control Panel (Developer settings),
  and its output folder must exist before the start.
- Closing by the window's close message still ends the game cleanly within a second (six unattended runs).
- Run-to-run spread in the alley stayed within about 1 game frame a second over an hour (72.7, 73.1, 73.0).

### Tool ideas
- 2026-11-10: a "wait until the level camera is live" check from the game's log would replace the fixed 115 s wait.

## Learned 2026-11-10 (closing on the OpenXR Simulator)

- Under the simulator the game's process shows TWO windows: the simulator's preview ("OpenXR Simulator - ...") first, the game's own ("darknessrecomp [...]") second. A close message to the preview only removes the preview; the game plays on. Ask the game's OWN window: it closes in under 1 s, in a level too (b025, three runs).
- `dk_close.py` (the game repo's build-scripts) does that and waits until no copy of the game is left; exit 0 = closed. Use it between runs instead of asking "the process's window".
- VR Bench's picture command returns both eyes in a level with simulator 1.7.1 (3 of 3, about 0.5 s each).

## Learned 2026-11-11 (jumping straight to other levels on the pretend headset)

- **A level jump works unattended.** Start the VR build with `DK_DEVMENU=1` and `DK_DEVMENU_MAP=<map>`; on the main
  menu the game's X (the Quest's B, right hand, through VR Bench) loads that map. Seen: `NY1_Chinatown` (the subway
  stairs), `NY1_Pier19`, `NY1_Cemetery`, `OW1_Cannon` (the otherworld), `NY1_Tunnel` (the opening car ride; it starts
  black). The log shows a `[DEVMENU] cheat #1` line when the doorway was taken.
- **Press order that is safe:** START, then the doorway button, then A, the doorway button again, and so on. The
  doorway button does nothing on the save notice; A there is OK; so A is never pressed on the main menu (where it is
  CONTINUE) unless the doorway failed there. One A straight after START is often lost while the notice fades in.
- **A level is up when the log shows a `[VIEW] ... (widened)` line** after the jump, 15 to 60 s later; the time differs
  from run to run, so pictures at fixed times after the jump are often the black loading screen.
- **The jump needs the story state the map has a data pack for.** A pack's number (`<map>_00002010_Load.XDF`) is the
  game key `DEFAULTSPAWNFLAGS` as bits: ny1 0x10, ny2 0x20, ny3 0x40, layer1 0x1000, layer2 0x2000, layer3 0x4000,
  layer4 0x8000 (so 00002010 = `ny1+layer2`). The developer menu's own line sets it first:
  `setgamekey("DEFAULTSPAWNFLAGS","ny2+layer1"); cachecommand("cg_blackloading(); campaignmap('NY2_Church')"); cg_rootmenu("begin_loadtransform")`
  (give it as `DK_DEVMENU_MAIN_CMD`). Without the key the jump arrives as `ny1+layer1`, and a map with no such pack
  stops on a black screen with "XamShowDirtyDiscErrorUI" in the log at about 500 frames a second. With it:
  `NY2_Church`, `NY1_Orphanage`, `NY3_Mansion` load (2026-11-11). Nothing is missing from the disc.
- A picture of the simulator's preview window comes back all black about one time in two, on either drawing method,
  while the game is drawing normally: proved by the game's own per-eye brightness log (`DK_XR_EYE_LIGHT=1`), which
  stayed dead steady over 40 s while 12 of 20 grabs were black. Take three and use the lit ones. Menus and films
  (the screen held in the room) do not show in the preview at all.
- `dk_place.py` (the game repo's build-scripts) does all of the above for a test copy of a build.

### Tool ideas
- 2026-11-11: read the picture from VR Bench's own picture command instead of the preview window, to lose the black grabs.

## Learned 2026-11-14 (the Quest layout, b030 on)

- **B skips cutscenes** (Tefa). In the Quest layout a B tap reaches the game as the pad's B on release.
- From b030 the VR build's menus are the plain pad: the Quest's X is the pad's X (the developer-menu doorway is the
  LEFT hand's X, not the right B any more); in a level the Quest layout applies (see the game repo's design note).
- **Power picks need the Darkness out and more than one power:** D-pad up / down with the Darkness out changes the
  power icon (top left) and the heads' glow colour; early in the story there is one power and nothing changes.
- The pause menu: START opens RESUME / CHECKPOINT RESTART / OPTIONS / ACHIEVEMENTS / QUIT TO MENU; CHECKPOINT
  RESTART asks "Are you sure?" with NO highlighted, YES below it.
- The journal (BACK) has INVENTORY / MAP / DARKNESS pages; the Darkness page shows the selected power.
- The game's window grab during a VR run is the simulator's black preview; the bridge's own `shot` is the real frame.

## Learned 2026-11-15 (posing the fingers on the pretend headset)

- **Bringing the hands into view:** VR Bench's input file can hold both pretend controllers anywhere in the room
  (`vb_input.Input().mode(poses="set").hand(side, grip=pose, aim=pose)`, positions in metres with the head at 1.7 m).
  12 cm below the eyes and 38 cm ahead puts both hands in view in a level; 6 cm below and 26 cm ahead fills the view
  with one hand. Write the "pass" mode again before closing, so the next run starts with free controllers.
- **The hand on the RIGHT controller is the body's bone 16** (fingers 38-52); the left controller's is bone 21 (53-67).
- The bridge's own picture (`shot`) shows the hands; a still hand in Chinatown's subway stairs makes a clean before /
  after pair (only ~0.5 % of the pixels around a hand change between two pictures with nothing changed).
- A finger turn is easiest to see as all four knuckles at once: one finger at the size of a small hand in view did not
  show clearly.

## Learned 2026-11-19 (the main menu on the pretend headset, b034)

- **The main menu is up when the game's command log shows `cg_rootmenu('MainMenu')`** (start with `DK_CMD_LOG=1`).
  `dk_sim_menu.py <build folder>` (the game repo's build-scripts) starts the VR build, clears VR Bench's old hand
  file, presses START and then A only until that line shows, and stops ON the main menu. Pressing A blindly a few
  more times picks CONTINUE and loads the level (it did once today).
- From b034 the main menu reads CONTINUE / NEW GAME / CHECKPOINTS / EXTRA CONTENT / OPTIONS / QUIT. The left stick
  moves the highlight one line per push (0.25 s push, 1 s apart); A picks; B goes back and the highlight stays where
  it was. QUIT -> stick down -> A on YES ends the game.
- `dk_vb_press.py <a|b|x|y|menu|up|down|left|right> [seconds] [r|l]` makes one VR Bench press.
- The game's own QUIT -> YES leaves a crash record on the way out (heap corruption, seen again today); closing by the
  window (`dk_close.py`) leaves none. Use the window close between test runs.
- The bridge's own picture (`shot`, half scale or less) shows the menus in the VR build; the window grab does not.
- State-o-matiC on the game's window says "menu or loading screen" on the save notice (a little of the picture
  moves); it has no taught screens for this game yet.

### Tool ideas
- 2026-11-19: teach State-o-matiC the main menu from the bridge's picture instead of the window grab.

## 2026-11-25: launched and driven OFF the screen, the person's window kept in front (flat, PC1, build b034)

`[verified-live 2026-11-25, n=1 run]`: a pretend Xbox pad (ViGEm) plugged in BEFORE the start and kept for the whole run
(the game pauses when its pad disappears), a watcher started before the program that moved its window past the left
edge of all screens 4 s after the start (SetWindowPos, no activate, not minimized) and handed the front back to the
person's window every time the game took it (at 4 s, 65 s and 66 s: three times in this run). Off-screen it keeps
drawing; PrintWindow (PW_RENDERFULLCONTENT) gives the real picture (1280x720). START (the first press, before PRESS
START showed, was lost) > A on the save notice > A on CONTINUE > the opening car ride. In the car ride the right stick
did not turn the view, also not in a control with the game window given the focus for 2 s: that ride does not take the
look on the flat build, so it says nothing about input from behind. Walking in a level from behind is still to be
checked. The window close (WM_CLOSE by message) ended it within 1 s.

## Learned 2026-11-28 (firing a gun on the pretend headset)

- The newest save starts in a cage with two enemies behind bars: they shoot, and a player standing still is dead in
  about three minutes (the death film, then the checkpoint again). Keep a test run shorter than that.
- The right trigger with empty hands draws the pistols by itself; the next pulls fire. The guns are put away again
  after a few seconds without firing. The pistols hold few rounds in this save (the counter showed 2): a handful of
  shots per run.
- The left trigger fired no gun (4 pulls).
- `dk_shoot.py <yaw> <pitch> [r|l|both|none] [shots] [--down M]` (the game repo's build-scripts) holds both pretend
  controllers at chosen angles and pulls a trigger; `dk_shoot.py pass` frees them (do it before closing).
- A pretend controller held level makes the pistols point at the floor: the hand pose was lined up for a real
  controller, whose handle axis points up when held like a gun.
- Bullet marks cannot be judged from pictures here (the view sways a little and the floor texture is pocked): read the
  `[SHOT]` lines in the game's log instead (`shot.log=N` through the bridge).
- The bridge's variables for a test (`shot.*`) appear only after the first shot of the run.

### Tool ideas
- 2026-11-28: a level jump to a quiet place with ammunition for shooting tests (the developer doorway, `dk_place.py`).

## Learned 2026-11-28 late (riding the Creeping Dark on the pretend headset)

- **The newest save (the cage) sits under a bright lamp: the Darkness does not come out there** (the button reached
  the game; nothing showed). Use the level jump to `NY3_Mansion` instead.
- **NY3_Mansion starts on a sunny beach**: skip the boat film with B, then wait about 90 s for the scripted darkening
  ("the sun shall fall into darkness"). After that the Quest's Y brings the Darkness out (yellow glow).
- **The Creeping Dark: the left trigger (the pad's RB) with the Darkness out.** It set off at once twice, the second
  ride running on about 45 s with the trigger let go after 4 s; then the level restarted from the beach start.
  After that restart the power did not fire again in five tries over three minutes (cause not known).
- During the ride the picture is low over the ground with the player's arms at the bottom; the snake itself is not
  seen in front of the view.
- `dk_place.py --keep` switched VR Bench off as it ended, so the kept game took no presses (fix pending in the game
  repo). Check that a press shows as a `quest pad` line in the game's log before trusting a run.
- The bridge's own pad (`bridge_pad`) works in a level but its presses land late (a D-pad press changed the power a
  few seconds afterwards): too slow for menus; use VR Bench presses where they exist.

### Tool ideas
- 2026-11-28: a level-ready check for NY3_Mansion that waits for the darkening (picture brightness through the bridge)
  instead of a fixed 90 s wait.

## Learned 2026-11-29 (one pistol and the left-hand dock on the pretend headset)

- In NY3_Mansion the pistols stay out for at least 20 s without firing (the "put away after a few seconds" above was
  the cage save). Two right-trigger pulls bring them out; fire once more before a picture to be sure.
- `dk_dock.py <right x> <right yaw> <left x> <squeeze 0|1> [seconds] [--lt]` (the game repo's build-scripts) holds both
  pretend controllers in view, the pistol pitched up 60 degrees so it shows, with the left grip squeezed or not; the
  controllers stay where they were put until `dk_dock.py pass` (do it before closing).
- A left-grip squeeze 3 s after the first shots of a run did nothing once; later squeezes worked (4 of 5).
- The bridge's own picture (`shot`) at 0.3 scale is enough to see which hand holds a pistol.
- In this build the bridge has no memory read: a number in the game's memory needs its own readout in the mod.
- Five level jumps in a row (`dk_place.py --keep`, about 85 s each) all reached the beach; closing by the window took
  under 1 s every time.

### Tool ideas
- 2026-11-29: `dk_place.py` could take the build's log folder and print the newest log's path when it ends (the log
  number changes from run to run).

## Learned 2026-12-02 (looking at the held gun on the pretend headset)

- **Moving the pretend head moves the body's own spots with it** (the hip and shoulder holster spots follow the head).
  A left-hip squeeze with the head moved 0.55 m to the side gave nothing. Put the head back at the standing spot
  (0, 1.7, 0, looking ahead) before any squeeze at a body spot; move it only for pictures.
- **Good views of a gun held 12 cm below the eyes and 38 cm ahead, pitched up 60 degrees:** from its right side, a bit
  low: head (0.5, 1.42, -0.4), turned 90 degrees left, 10 up: the whole gun, the grip and the magazine well. Straight
  on, the arms hide it. From below (0.17, 1.25, -0.3, 75 up) the grip's bottom shows, but the eyes see very different
  pictures that close.
- **A head pose takes about a second to show** in the bridge's picture: wait 1.5 s after setting one before the picture.
- The level darkens by itself (the scripted "the time of darkness comes"); pictures taken after it are dark: brighten the
  crop before judging. The bridge's picture is both eyes side by side; the right half is the right eye.
- The bridge's own picture works whatever the window grab shows, in a level too (eight in a row today).

### Tool ideas
- 2026-12-02: a "view" helper that sets the pretend head to a named camera spot (front, right-low, below) and waits
  until the picture has changed, then puts the head back: three hand-typed poses and a fixed wait today.

## Learned 2026-12-02 evening (the Darkness out, hands put where they bump)

- NY3_Mansion: the scripted darkening ("the sun shall fall into darkness") came about 25 s after the level was live
  and was done within about a minute; a short Y tap (0.15 s; held 0.3 s opens the power wheel) then brings the
  Darkness out: the two heads at the shoulders and four tentacles above.
- The heads animate all the time: before / after pictures of a head need a big change to be read.
- `dk_touch.py <gun|hand|chest|face|rface|open>` (the game repo's build-scripts) holds the pretend hands where they
  should bump into the body, each other or the gun; `pass` frees them.
- The pistol is put away again by itself after a while without firing (once within about 30 s in NY3_Mansion): draw
  it again right before a test that needs it in hand (`gun.model_a` 124 = held, 0 = not).

## Learned 2026-12-02 night (the Darkness heads, pretend headset)

- With the Darkness out, the two heads sit about 19-23 game units (about inches) from a pretend hand at rest. The
  pretend left hand reaches them about 0.5 m ahead of the eyes, 0.15-0.45 m to a side, at eye height (3 units at the
  closest); the 47-bone head is on the left, the 48-bone head on the right.
- A head's sway is big: a test move of 5 units cannot be read against it; 20 is unmistakable.
- A sweep of pretend-hand spots with a bridge reading at each (0.8 s a spot) works from a script: the bridge's Python
  client (`bridge_client.Bridge`, `request("get ...")`) beside the VR Bench hand writes. A loop of hand moves with no
  reading in between tells nothing.
- Frame rate in NY3_Mansion with the Darkness out, the pretend headset: about 111 game frames a second (3 x 10 s).

### Tool ideas
- 2026-12-02: `dk_touch.py at <right> <up> <forward>`: the left hand at any spot from the eyes (written as a scratch
  twin this session; to go into the game repo's script).

## Learned 2026-12-03 (the pretend headset, VR build b070 / b071)

- **In a level, the Quest's Y is on the LEFT controller** (the Darkness out / in); a Y "pressed" on the right controller
  does nothing. X is left too, A and B right.
- **The menu button (left controller): a tap opens the journal, held 0.8 s opens the pause menu.** In the pause menu
  the left X takes the developer doorway (when the build runs with the developer-menu switch).
- **The developer menu's item commands give nothing from the pause-menu doorway:** `cl_additem("weapon_ShgCombat")`
  and `cmd_forced(giveall)` ran without an error and the inventory did not change. The weapon template names are in
  `Content/Gui/CubeWnd.xcr` (INGAME_ITEM). A long gun has to come from the story (a level whose enemies drop one).
- NY3_Mansion: the beach is bright for about 90 s after the boat film (B skips it), then the scripted darkening; only
  after it does Y bring the Darkness out.

## Learned 2026-12-03 afternoon (the pretend headset, VR build b073 / b075)

- **Every gun can be put in Jackie's hands without the story:** the VR build's give switch calls the game's own pickup
  by template name (bridge `give.item <n>`, `give.set 1` = the five long guns, `give.set 2` = all 14; launch switch
  `DK_GIVE=long`). This is the unlock-everything route. All 14 names given in NY3_Mansion with no crash.
- A new long gun goes straight into the right hand by itself; the SMG is dual-wielded by the game (one in each hand).
- **The game runs TWO player characters** (the one it plays and the one it draws): anything done "once per character"
  must remember both, or it repeats every tick.
- The pistol's handle is hidden under Jackie's sleeve from the eyes and from the side: a picture of the magazine well
  needs another angle (from below) or is left to the person in the headset.
- After a moment the beach darkens to night (the scripted darkening): pictures after it need brightening to read.
- Tools: `dk_parts.py catch` (left grip at the well + B, pull down, push back) and `dk_parts.py eject grip|free` (B
  with the left hand on the front grip or free) in the game repo's build-scripts.
- Tool idea (2026-12-03): a "look from below" head pose for pictures of the magazine well.

## Learned 2026-12-17 (fingers and the Darkness heads on the pretend headset, VR build b087)

- **The pretend hands jump from place to place:** a hand "moved" by rewriting its place every 10 ms still reads 2 to 5
  times the asked speed inside the game. For anything about how fast a hand came, move it with a steady-speed loop
  (`dk_fingers.py smooth` in the game repo's build-scripts) and compare slow against fast, never trust the number.
- **A level is in play when the bridge's `fingers.frames` climbs past 50** (the player's hand step runs): a ready
  check that needs no picture and no fixed wait. `heads.seen0` climbing = the Darkness is out; press the left Y
  (0.15 s) every 15 s until it does (the scripted darkening takes 30 to 90 s after the boat film).
- The left head (the 47-bone one) is reached by the pretend left hand at 0.35 m left, 0.05 m above the eyes, 0.45 m
  ahead (`dk_head_sweep.py` finds it again when it has moved).
- Turning the pretend head turns Jackie's body and the heads with it: a head cannot be brought into view that way
  while a hand rests in it. Test values that act on both heads with nothing touched (`heads.test_look`,
  `heads.test_tint`) give clean before / after pictures straight ahead.
- The build script started from Git Bash as `cmd //c home_build_darkness.bat` does nothing and says nothing; start it
  as `cmd.exe //c "<full Windows path>"`, and check the new program's fingerprint before launching.

### Tool ideas
- 2026-12-17: `dk_place.py` could end on the `fingers.frames` check and the Y loop itself (a `--darkness` switch).

## Learned 2026-12-22 (Moves on the pretend headset, VR build b088)

- **Start the robot's hands only AFTER the level is live.** With the hands already running, the menu route into a level did not take (the doorway never opened; n=1); stopped, the same route worked at once.
- **The pistol asked for right after the level starts drops out of the hand within a minute** (n=3 over two days). Ask again and watch `gun.model_a` for 20 s before any test; the second one stays.
- A window picture in NY3_Mansion after the darkening is near black (mean 3 of 255): numbers through the bridge, not pictures, for anything on the gun.
- `dk_moves.py <build folder>` plays the slide and the magazine frame by frame the way the Enhanced VR Presence app does, with no app open, and checks 19 readouts.
- **Reaching a gun:** a weapon number already carried: `holster.want N`. A gun NOT carried yet comes into the hand by itself when given (`give.select 1`, `give.item N`), but only the first such pickup of a level did (2026-12-22, n=2 levels): after it, another gun of the same number (every pistol-class gun is number 1) brings the first 1911 back, and one pickup went into the second inventory instead.
- The two Otherworld rifles (give table 6, 7) draw the assault rifle's model.
- `dk_two_all.py` runs every gun through: known, placed, lined up, front grip dock, two-hand aim. About 12 s a gun.

## Learned 2026-12-22 (every gun reached, VR builds b089 to b091)

- **Any carried gun into the hand:** `holster.want_uid <uid>` (the uid is in `holster.inv`). The number route (`holster.want N`) only ever finds the first gun of a number, and every pistol-class gun is number 1.
- **Give names for the rest:** table 15 the .50, 16 the SO2, 17 the Mauser, 18 the WW1 rifle. The .50, the SO2 and the revolvers only draw in the New York levels (NY3_Mansion), the Mauser and the WW1 rifle only in the Otherworld (OW1_Trench).
- A second pistol picked up while one is held moves the first to the left hand's inventory (the game's dual wield); it is still carried.
- A gun asked for in the first 20 s of a level may read "no gun seen yet"; wait, then ask again.
- `dk_two_all.py g<N>` gives a gun and takes it by its new uid; it also checks the handle (dock, pull, rack) and the magazine (dock) on each gun that has them. About 25 s a long gun.

## Learned 2026-12-23 (VR build b092)

- **A carried gun's uid does not last.** The game makes the items anew when its two hands shuffle: read `holster.inv` right before
  `holster.want_uid`. In NY3_Mansion the rounds tell the pistols apart: SO2 12/12, .50 8/8, revolver 6/6, 1911 7/7.
- Five gives in a row (`give.item` 15, 16, 11, 8, 12) all land since b090; wait for `give.waiting` 0 between them.
- The game bridge's own picture (`shot <file> 0.5`) works in a level: dark, but the gun and the hand can be seen.

## Learned 2026-12-23, later (guns shot empty, VR builds b093 to b095)

- A second gun of a kind already carried: with `give.select` 1 it replaces the first (no spare magazine), with 0 it adds one spare
  magazine to the long guns. Two gives of the assault rifle with 0 = 20 rounds and two magazines.
- A long gun shot to 0 with a spare magazine fills itself; with none the game takes the next weapon by itself.
- A pistol, revolver or SMG with 0 rounds cannot be kept in the hand by asking for it: give it again first.
- Free camera (`fly`): bring the pretend head home BEFORE switching it off, or the body walks after the head (in NY3_Mansion off
  the pier, into the water).

## Learned 2026-12-24 (the three deep check fixes, VR builds b095 and b096, pretend headset)

- Asking for the weapon that is already in the hand (`holster.want N`) PUTS IT AWAY. Ask only while `holster.held` is not N.
- `dk_two_all.py` has no help text: any word it does not know starts the whole check, and it first gives every gun. After it the
  pistol number (1) can be another pistol than the 1911: a 1911 check needs a fresh start of the level.
- NY3_Mansion: three seconds of running forward goes off the pier. Jackie drowns and the game plays a film with more than one
  Jackie and a camera that flies round him, over and over: every reading of the hands or the body is worthless from there on.
- The game bridge's own `shot` and a grab of the window were both black tonight; the simulator's own picture (left eye) was right.
- The pretend headset cannot switch ONE controller off.

### Tool ideas

- VR Bench: a switch that makes one controller "not seen" (for "the left controller is out of the headset's sight").
- A run script should stop by itself when the camera has left the body (the picked body changes address several times a second).

## Learned 2026-12-24 (the loading scenes and the trenches, pretend headset)

- **OW1_Trench kills a player who stands still.** The level starts lying in a trench with a soldier in front; one to one and a half minutes after it
  is live he shoots, and Jackie dies again after every return. Tefa: move to the LEFT to get out of his line. Do that first
  whenever this level is needed alive.
- **Each death shows a short death scene** (a face, a cross with birds, white flashes; "Skip" top right). Handy for looking at the
  scenes' colours without playing: stand still and wait.
- `dk_place.py ... --scene` starts a level without the black loading picture, so the level's own loading scene may show.

## Learned 2026-12-26 (the holster slots, the wheel on B, the hidden left gun; VR builds b101 to b105, pretend headset)

- **The game pairs every pistol**: with one in the right hand it keeps another gun of the same item number in a second item list ("inv2", its number + 512: #513) as the left gun. `holster.inv` shows both lists; a test that reads only the first list sees a pistol "vanish".
- Other characters' guns go through the same pairing at the level's start (an SMG, number 4, magazine 30).
- A test that sets `holster.place_ms` to 0 must put 10000 back itself, also when it stops half way: with 0 a gun picked on the wheel waits for no holster and every "waits for a holster" check fails.
- `dk_slots.py` ends with the 1911's magazine OUT (its quick-B check). A check of "B drops the magazine" run after it on the same pistol reads "no eject": start from a gun with its magazine in.
- The first weapon asked for within seconds of the level going live can fail to come into the hand (once in nine runs: the assault rifle from the wheel). Wait about 20 s, or ask twice.
- A picture of the open gun wheel: the simulator's own left-eye picture shows it; the wheel hangs 0.45 m in front of the standing head.
- The frame rate standing still on the pier, pretend headset, with the recorder on: 61 to 66 eye pairs a second (119 to 134 game frames), read 80 s after the level is live.
- Two full passes of the hand checks need a fresh start of the level each: after `dk_pair.py` the bag holds copies of each pistol.

### Tool ideas
- 2026-12-26: `dk_place.py --ready` that waits until the first weapon stays in the hand (take, wait, take again), so no check starts on the level's first seconds.
- 2026-12-26: one runner that starts the level and runs `dk_refill.py`, `dk_pair.py`, `dk_dc.py`, `dk_slots.py` in the right order with a fresh start where needed.

## Learned 2026-12-26 afternoon (every Darkness power, VR build b106)

- **Every Darkness power and Darkness level 5 by a switch:** start with `DK_POWERS=1` or set the bridge's `give.powers 1` (testing only). In NY3_Mansion on the pretend headset it wrote three times in the level's first second and then stayed; no crash. Whether each power can be picked and used was not looked at yet.
- `dk_vr_headset_mansion.ps1` in the build folder: the real headset, X (left hand) on the main menu jumps to NY3_Mansion with all 14 guns and the powers. `dk_ammo.py 2` then gives the long guns two spare magazines each.
- **The save is one file per kind** (`Chapter1`, `Chapter2`, `Checkpoint`, `_profile`) in the Documents folder of the port; `Checkpoint` is rewritten the moment a level goes live, also after a level jump. Named copies are kept beside it in `_named-saves`.

## Learned 2026-12-26 evening (every gun reloads by hand, VR build b108, pretend headset)

- **OW1_Cannon is the quiet Otherworld level**: the Mauser and the WW1 rifle draw there and nothing attacked a still player for four minutes. Use it for Otherworld gun tests, never OW1_Trench (a dead player holds no gun, and every gun readout is nonsense).
- **Hand reload, every gun:** left grip at the left hip takes ammunition; magazine guns push it up into the well (B drops the old one), the combat shotgun, WW1 rifle, Mauser and revolver take it on reaching their loading spot; after running dry a rack: left grip + left trigger on the slide / handle / bolt and pull back, or on the pump and pull back then forward. The revolver needs none.
- **Reserve for tests:** the bridge's `reload.set_mags N` gives a rifle or shotgun N spare magazines; pistols, SMG, revolver and Mauser need a second gun of their kind (`give.select 0`, then `give.item N`; take the wanted gun again afterwards).
- `dk_reload_all.py g3 g5 g2 g4 g1 g8 g15 g16` runs the whole reload per gun; an automatic gun fires two or three rounds per tap.
- The no-damage cheat through the pause menu's doorway did not go in from the pretend controllers (`dk_god.py`).

- **2026-12-27: NY3_Mansion goes from daylight to night by itself**: sunset about a minute after the level is live, dark by about two minutes (seen on four level starts). Anything that needs daylight (a picture, a daylight measurement) has to be done in the first minute; the dark needs only a wait. One start in five put the player on the boat ride (the arrival) instead of on the beach.
- 2026-12-27: the game window's own picture is still pure black on the pretend headset; the OpenXR Simulator's capture works (left eye, or both eyes as a red/cyan picture; never the right eye alone).
- 2026-12-27: a magazine taken from the hip and dropped leaves that gun with its magazine out until it is loaded again (the reload state is kept per gun), also across weapon switches. A test that needs a gun that fires should run before any test that only takes magazines, or restart the level.

- **2026-12-27: check the game is on the pretend headset before trusting a start.** If VR Bench's start is refused (for
  instance while the game played before is still letting go), the game starts on the real headset's runtime and takes no
  pretend presses: every `pad` line in its log reads `buttons=0x0000` and the level jump is not taken. Close it and start again.
- 2026-12-27: a helper script that imported `dk_try.py` used to switch VR Bench off when it ended, under a game kept running
  (`dk_place.py --keep`): sticks and presses then did nothing while the head still moved. Fixed the same day (`dk_try.arm()`).
- 2026-12-27: the simulator's own capture shows both eyes only while its red/cyan preview is on; that preview costs frame
  rate, so switch it off before measuring. The window picture (`take_shot`) came back all black twice in NY3_Mansion.
- 2026-12-27: the body-turn check: put the pretend head 60 degrees to the side (yaw 1.047, radians, + = left) and read
  `body.off` / `body.turned`; a left stick push of 0.5 back for a second is a safe walk on the mansion's beach.

## Learned 2026-12-28 (hands, the body and shots on the pretend headset)

- **Seeing the hands:** both held low in front, the head pitched -40 (from the side) or -75 (from above); from behind the sleeve hides them.
- **Seeing the body from outside:** the fly camera (`evp.json` kept saying fly), the head put back to z 0.2, y 1.2, pitch -20 shows Jackie's back.
  His coat covers the legs from every side tried.
- NY3_Mansion is bright for about a minute after it is live: pictures of the body go first. Later ones need brightening.
- **A value the bridge "does not know" although the build has it = its table is full:** the bridge's `info` now says `vars_refused`.
- The bridge serves one caller at a time: keep one connection and do every `get` and `set` through it.
- A gun already carried and full answers "0 given" to `give.item`: ask for it by its number (`holster.want_uid`) instead.
- With the pretend controller held level (pitch 0) a pistol's barrel points DOWN; the scripts that shoot ahead pitch the hand up 60.
- The simulator's own picture works at night; a picture of its window sometimes comes out black.

## Learned 2026-12-28 evening (guns, wheel, journal and frame rate on the pretend headset, VR builds b121 to b150)

- NY3_Mansion's opening is loud and scripted for about 14 seconds: measure sounds and hands after it.
- NY1_Chinatown starts in the station, at the foot of the stairs: left stick forward for 3 to 4 seconds and you stand in the open street,
  the heaviest place seen so far (a good spot for a frame-rate check). Enemies shoot there: type the no-damage cheat first
  (`cmd_forced(godmode)` through the pause menu, needs the developer menu switched on at the start). Killed = back at the foot of the stairs after a load.
- The rate counter that counts drawn hands stands still in films, loads and deaths: a window that reads 0 is one of those, not a freeze.
- The pretend headset never goes over 90 pictures a second: a build that reads 90 may have room left, look at the threads' and the card's load.
- A firing test runs the gun dry, and a dry gun looks like a gun that does not fire: refill first.
- The reload button swaps pistols in some states; the journal's pages turn with either stick; the weapon wheel opens round the hand that pressed (since b139).
- For level shots with the scripts that take the hand's pitch in degrees, 85 is level.
- 2026-12-28: the window tool measures 2240 x 1260 for this game on a screen set to 175 percent: that IS the 1280 x 720 window, not a wrong size.

## Learned 2026-12-31 (heat and frame rate on the pretend headset, VR builds b150 to b153)

- Measure with the drawing method the headset build uses (`rtv`). With `rov` the graphics card is the only limit and every place reads about 45.
- After the no-damage cheat goes in, wait two seconds before moving the stick, or the walk does not happen. Look at a picture before calling a place the street: the start of NY1_Chinatown is the foot of the station stairs, white tiles left and right.
- 5 seconds of left stick forward from there ends in the open street, beside a rolled-down shutter on the left.

## Learned 2027-01-01 (the graphics card's time per pass on the pretend headset, test copy b154)

- The street recipe worked first time: level live, 6 s, the no-damage cheat, 2.5 s, left stick forward 5 s, then a picture from the pretend headset's own capture: the rolled-down shutter is on the left, a lit shop front ahead.
- Standing there the game draws about 73 eye pairs a second at the 2x3 inner picture and about 86 at 1x1 (there the processor is the limit).
- A street frame has about fifteen lights, each drawn as a shadow pass and a lit pass over the whole picture, then four full-screen draws for the glow.
- NY3_Mansion's first 20 seconds are its opening: the rate climbs from the mid 70s to 90 while it runs. Measure daylight between 20 and 60 s after the level is live.
- The card timer (`dk_card.py arm`) needs the game started with the pass ledger's path set; its files come a few frames after the request.

## Learned 2027-01-01, later (the outer picture shaded more coarsely, test copy b155, pretend headset)

- The walk into the Chinatown street is one command now: `dk_street.py <test folder>` (the no-damage cheat, the wait, five seconds forward).
- The player's place can change by itself after that walk (seen twice in one run: the draws a frame went 2,321, then 2,592, then 1,702 and stayed). Compare two readings only when their draw counts are the same.
- A picture of the game's window taken with the window grabber comes out black on this build (it catches the pretend headset's preview window). Use the pretend headset's own capture; it gives 898 x 421.
- The live checker's "wait until ready" has no ready line for this game: wait for `dk_place.py`'s own "level: live".
- In the street the graphics card's time follows the number of pixels filled, not how finely they are shaded: a coarser shading rate gains about 6 %.

### Tool ideas
- 2027-01-01: a way to hold the player on one spot for a measurement (the place drifted between readings).
- 2027-01-01: a picture straight out of the drawing layer at full size, so two ways of drawing can be compared by number.

## The Darkness speaking (2027-01-01)

- **Where it speaks, every time:** NY1_Chinatown, in the first seconds of walking from the station stairs into the street (seen on three starts in a row, about 4 s long). So the level jump to `NY1_Chinatown` plus the walk of `dk_street.py` is the fast way to a speech; it happens once per level start.
- **Anywhere, for as long as wanted:** the VR port's live value `fx.voice_force 1` holds the game's speech screen effect up (no sound); back to 0 lets it fall again. `fx.voice_seen` is the game's own amount (0 to 1), `fx.voice_spoken` counts real speeches that ended.
- The game's data names speech for these levels too (not visited): NY1_Orphanage, NY2_GunHill, OW1_Trenches, NY3_Pier, OW2_GermanHQ.
- The street's draw count can change by itself while standing still (2,300 to 2,500 draws, later 1,702): read the draw count of every measurement before comparing two.
- `tasklist | grep "darknessrecomp\|python" | head` can hide the game behind the python lines: grep for the game alone.

## Heat and frame-rate measuring (2027-01-02)

- **Before any frame-rate or heat reading, check nothing halves the pictures:** an OpenXR frame-generation add-on left running for another game hooks into this one too (seen: exactly 45.0 pairs a second on the pretend headset's 90). For one start, the add-on's own off switch as an environment value: `XRFG_DISABLE_OFXR_BRIDGE=1`.
- The VR port's live value `cores.dump 1` writes every thread with its load, kind and name to the game's log (lines with `[CORES] thread`), with nothing else changed.
- Watts are the number to compare between two ways; the degrees climb through a whole sitting and follow the order of the readings.
- `dk_heat.py --settle 20 --window 120 --rounds 1 "none:" "way: name=value name=value"`: the live values are put back at the end by itself.
- **Hold the pretend headset at the real headset's rate:** start with `OPENXR_SIM_REFRESH_HZ=72` (seen: exactly 72.0). Without it the simulator runs at 90 and a game that is not held there works harder than a player's.
- Heat readings drift up to 5 W while the chip warms: take the ways in turns, there and back, and compare the pairs.
