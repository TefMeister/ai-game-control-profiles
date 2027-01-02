# silent-hill-2: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people.

## Menus

- 2026-10-24: Content warning (press any button) > main menu with CONTINUE highlighted first > loading > PRESS ANY BUTTON TO PLAY > gameplay. Enter gets past every one.
- 2026-10-24: 2026-10-24: The main menu's own functions can be called through the UEVR MCP instead of the cursor: the live MainMenuWidget_BP_C (search 'MainMenuWidget_BP_C /Engine'), HasSlots() says whether a save exists, ContinueGame(Movie=null, NonSkippableLen=0) loads the newest save. In VR mode the window mirror does not draw the menu text, so the recorded checkpoints do not match; the functions are the reliable way.
- 2026-12-11: into play from the main menu by the connector alone: Enter on CONTINUE, the pawn in 6 s, four Enters 8 s apart pass PRESS ANY BUTTON TO PLAY. State-o-matiC says 'vr' in play (the alive_log heartbeat) and 'paused' at the main menu.

## Controls

- 2026-10-24: Keys reach the game both by PostMessage to its window and by SendInput with the window in front.
- 2026-12-22: sh2vr b163 and later answers on the MCP Game Bridge's named pipe (mcp-game-bridge-<process id>): the mod's tuning values (arms.*, holster.*, fly.*, evp.*) can be listed, read and set while the game runs, with no window focus; the mod repo's tools/sim/bridge.py does it.
- 2026-12-22: Items by the connector: the pawn's Items component (class SHCharacterPlayItemsComponent) has CollectItem(ItemDataRowName, ItemQuantity, AddNewItemFlag): 'Pistol' 1 gives the handgun (it arrives empty), 'HandgunAmmo' 30 gives rounds. It also has SHDebug_Character_Items_GiveAllWeapons / GiveAllItems / UnlimitedAmmo (not run yet).
- 2026-12-29: the flashlight on the pretend headset: post the key F to the game's window (quietkey.py), 28 of 28; its light is the field LightMain of the Flashlight_BP_C in the level, 13.4 on and 0 off with the mod.
- 2026-12-29: walking on the pretend headset: VR Bench switched on BEFORE the start (vrbench.py start <exe>), then its left stick; without it neither its stick nor the connector's pad moves James (the garage, 100 s lost).
- 2027-01-01: the UEVR connector's own script language (its lua exec) in this game: functions are called with a DOT, not a colon (uevr.api.find_uobject(...), uevr.uobject_hook.get_objects_by_class(...)); an object's fields and functions are NOT reachable by name (pawn.RootComponent and pawn:K2_GetActorLocation() are nil); mcp.read_property(<address as a number>, "Name") gives an object field as an address and nil for a struct; mcp.read_double / read_int / read_ptr(<address>) read memory; there is no io. So: take addresses from the connector's objects_by_class, read numbers raw.
- 2027-01-01: where a placed thing's numbers sit in memory (doubles, cm): a scene component's world box at +240 (middle x y z, half sizes x y z), its turn at +576 (x y z w), its place at +608, its scale at +640; a static mesh component's shape at +1416, a shape's own box at +512; an instanced component's copies at +1536 (128 bytes each). The mod repo's blueprint/readout.py reads a whole loaded area with them in 27 s (6,605 drawn things, 625 points) and checks them against the player's own place first.
- 2027-01-01: the makers' enemy spots by class: LyingFigure_SP_FW_C, Creeper_SP_C, MysteriousFigure_SP_C, with SHAmbushPoint_C, TriggerSpawner_BP_C and SpawnPoint_BP_C; items are ItemBase_BP_C, the med kit box ItemsContainer_FirstAidKit_BP_C; an object whose name is numbered 2147... was made while the game ran.

## Save spot

- 2026-12-10: every save file carries its place label in plain text near the top (`Autosave` / `SavePoint`, then a
  name like `EastCity_Start_A`, `PrisonGunRoom`): `strings -n 8 SaveGameData_N.sav | head` names a slot without
  loading it. Our named saves (the mod repo's `saveswap.py list`): `town-start-big-map` (James at the big map),
  `prison-armory-all-weapons` (calm, the heaviest spot for the processor), `room-after-garage`,
  `martins-street-savepoint`, `first-encounter-autosave-a` and `town-further-on-james-is-killed` (both the first
  Lying Figure street: enemies, not for still tests). Slot numbers in older lines are out of date: use names.

- 2026-10-24: Only one save, 'Continue' loads it: the prison armory with every weapon (a heavy spot, good for frame-rate tests).

## Hazards
- **"Your controller has been disconnected" box (2026-12-10).** It comes up by itself now and then during unattended runs on the simulator (seen four times in two hours). While it is up the game sits at a flat 90 pictures a second (11.1 ms) whatever is switched, so every frame-time reading taken with it up is wrong; a timing run read 11.10 ms on nine lines in a row because of it. It is the game object `LostPadWidget_BP_C` (native class `/Script/GameBase.LostPadWidget`): its `IsVisible` is true while the box shows, and `IsInfoTypeDisconnected` says which kind. Enter dismisses it (the box says so) and changes nothing else in play. Why the pad drops is not known. `[verified-live 2026-12-10, n=4]`

- 2026-12-10: frame TIMES read about 35 % high for an hour (12.4 -> 17 ms at the armory) while a heavy analysis
  program ran beside the game. Before trusting a time, compare the base with the last known one; counts of draws
  (the mod's `sh2vr_cmdcount.txt` log line) do not suffer from this.
- 2026-11-06 (headset runtime, nobody wearing it): attach UEVR only once the warning screen is up (attached during the
  splash it hung and the game died). Ten 'Failed to initialize Framework' lines are normal before it comes up. Enter by
  PostMessage passes the warning and the 'press any button' in VR; the main menu's ContinueGame loads the save; 1 takes the
  pistol out; F toggles the torch. State-o-matiC says 'frozen' while the plugin's frame counter runs on: a false alarm in VR.

- 2026-10-24: A 'Compiling shaders' screen (about a minute) comes before the warning screen whenever the shader cache was invalidated (a VR inject or a changed pak); keys do nothing until it ends.
- 2026-10-24: The Steam launch does nothing if the game is already running: it only focuses the old window, and a plugin file copied meanwhile stays locked and old. Close the game first.
- 2026-10-25: The UEVR injector keeps running after the game closes. Close it too when the session ends: it lives in the game folder, so Discord shows "playing Silent Hill 2" for as long as it runs (it ran for four hours once).
- 2026-10-24: Attach VR (the injector window) BEFORE the route reaches its key steps, or do it between steps: the injector window comes to the front and the route stops at 'the window is not in front'. Resume with run --from 4.
- 2026-10-24: 2026-10-24: With UEVR attached but no headset connected (Virtual Desktop runtime idle), UEVR logs 'Failed to initialize Framework on DirectX 12' over and over, and the PRESS ANY BUTTON TO PLAY screen takes no input at all (keys, clicks, gamepad). Either have the headset on, or launch with XR_RUNTIME_JSON pointing at the OpenXR Simulator's json so the simulator plays the headset.
- 2026-10-24: 2026-10-24: Started straight from its exe (not through Steam) the game does not know the Steam user, writes a fresh profile in the SaveGames root and shows NO Continue (the menu is New Game first; a blind Enter opens the New Game settings). Fix: set SteamAppId=2124490 and SteamGameId=2124490 in the environment before starting the exe; then the save is found.
- 2026-11-22: 2026-11-22: the game writes its own Raytracing=On back into GameUserSettings.ini at exit, and re-applies it on a load; our plugin holds ray tracing off from b038 (tuning.cpp). The plugin also switches two injector settings by itself after the picture is up: the frame warp at 10 s (VR_RenderingMethod 0 -> 3) and the ghosting fix at 20 s; config.txt holds only their starting values. A window on top of the game spoils a screen grab: put the game window topmost first (SetWindowPos, no activate).
- 2026-12-11: 2026-12-11 (pretend headset, b087): the console quit through the connector closes the game in 3-4 s with no box, no dump and no crash folder, but the process ends with 0xC0000409 (the simulator's own close fault), so the collector's run card can read 'crashed'.
- 2026-12-22: on the pretend headset the simulator's hands ride along with the head: when the head is moved (a fly camera, a pose sweep) a hand's distance to a body spot changes unless the robot pins the hands at room places first.
- 2026-12-22: The save first-encounter-autosave-a kills James within 40 s of play when nobody plays. Slow the enemy first: write CustomTimeDilation 0.03 on every Character that is not the pawn (it nearly stands still, still takes hits, its body follows a move; at 0 its body does not follow a move and shots miss). An enemy's health: its healthComponent (MaiHealth) field _Health (a Lying Figure: 180; a pistol hit is 50); at 30 it is downed and takes no more shots.
- 2026-12-22: On the first-encounter street save the game has its Pistol in hand again right after any RequestUnequipWeapon; a lowered gun's shots spread about 15 degrees: put a test target within 60 cm of the gun's line start.

- 2026-12-27: Alt+Enter is the game's full-screen toggle, and it also answers to an Enter POSTED to its window while the Alt key is down anywhere on the PC. A helper that taps Alt (to hand the front window on) beside posted Enters flips the window between its windowed size and a borderless full screen at every Enter, and each flip rewrites GameUserSettings.ini (FullscreenMode and the sizes). Use a key code nothing uses (0xE8) for that unlock tap. The injector's log shows each flip as a `Real backbuffer width` line.
- 2026-12-27: the game keeps its screen mode and size in SaveGames/<id>/PlayerProfile.sav (GFXSettings inside), not only in GameUserSettings.ini: an ini edit of the window mode does not hold by itself.
- 2026-12-27: the engine's own whole-frame graphics-card time can be read from the running game (a 32-bit count in the exe's data, 1e-07 s units; the mod repo's recon 2026-12-26c `gputime.py`). It keeps falling when the frame is held at the headset's pace, so use it for every A/B of a setting; frame time x card load under-reads big savings.
- 2026-12-27: named save `very-beginning-car-park`, standing for 25 minutes twice with nobody playing: James was not hurt. Calm enough for long still measurements.

- 2026-12-27: the game's helper threads write the NEXT frame's drawing lists while the current frame is still being finished. Anything that groups graphics commands by frame must follow each command list to the moment it is handed to the card (the queue's ExecuteCommandLists), not cut at the present call: a cut at present mixed two frames.
- 2026-12-27: Direct3D clock marks (timestamp queries) put into the game's own command lists are accepted in play on the pretend headset (about an hour, no crash); the mod's step timer (sh2vr_gputimer.txt in the profile, build 200 and later) writes a table of every drawing step's time.
- 2026-12-27: named saves standing unattended for 15 minutes each with nobody hurt: town-start-big-map, martins-street-savepoint, room-after-garage (pretend headset).
- 2026-12-29: New Game, waiting 9 s or more at 'press any button to play', could end the game at the first frame of the opening scene (the engine's own end-of-frame loop; about 3 in 10 on the pretend headset). Guarded in the mod since b211: the log says 'endwalk: ... walked past' for each time.
- 2026-12-29: our own snapshots (sh2vr_eyeshot.txt) made the right eye black for one frame each, up to b211: never take one while light is judged on such a build. Cured in the source after b211 (a compute step).

## What failed

- 2026-11-06: UEVR attached about a minute after the Steam launch with the headset connected but not worn: UEVR's log stopped
  right after 'Hooked DirectX 12' (its VR side never came up, no OpenXR line), the game died within a few minutes with no crash
  folder written, and the session only noticed when it tried to close it. Next time: a State-o-matiC verdict right after the
  attach, and attach only once the warning screen is up.

- 2026-12-22: Turning the VR view from a script with the real headset lying on the desk: nothing worked. Turning James or his controller through the connector, a right-stick push through the connector's pad, the pack told to forget its direction, and the injector's rotation offset turned by 60 degrees (it reads the view's yaw, -15) all left the picture as it was. Move James instead: the view looks along world yaw -15 from wherever he stands.
## Learned 2026-11-21 (evening, simulator, The Optimizer's first run)

- Into play with the connector alone (no VR trigger, no window focus script): Enter at the warning (a press during the
  splash before it is lost; the main menu widget `MainMenuWidget_BP_C /Engine/Transient` exists only once the warning has
  passed, so search for it to know), `uevr_invoke_method` ContinueGame on it (`{"Movie": null, "NonSkippableLen": 0}`),
  wait until `uevr_get_player` names `SHCharacterPlay_BP_C`, then Enter at PRESS ANY BUTTON TO PLAY: the first came a
  moment too early, the second passed it `[verified-live 2026-11-21, n=1]`. A stray Enter in play did not open the save
  menu (`GameplaySaveMenu_Widget_C` IsVisible stayed false) at the armory save point.
- The connector cannot pull a VR trigger: `uevr_vr_input` only reads the controllers.
- The console's `god` does nothing: the controller's CheatManager is null and `EnableCheats` creates none; the
  character's bCanBeDamaged stays true `[verified-live 2026-11-21, n=1]`. No god mode for unattended runs.
- The injector line `Scene state passed to FSceneView constructor is null` is also written in starts that do NOT crash
  (once about 1 s after the injection, the game ran on). It is not a crash sign by itself; `[Exception Handler]` is.
- The connector answers only once UEVR has loaded (about 10 s after the window): calls before that fail with an HTTP
  transport failure. Wait and try again; it is not a dead connector.
- The connector's cvar address `/api/console/cvar?name=<cvar>` and `/api/console/command` (POST `{"command": ...}`)
  answer on port 8899. DLSS Balanced: r.ScreenPercentage reads 58.
- Frame times under the frame warp: the game's own frame time is what an OpenXR frame meter sees (one OpenXR frame per
  game frame; the warp makes up the other eye inside that frame, it adds no frames). The plugin's `alive: ... ms avg`
  line agrees with such a meter within 0.1 ms `[measured 2026-11-21, n=2 runs]`. In the armory on the simulator: about
  65 frames a second (15.4 ms), the slowest 1% at 19.8 ms, the graphics card about 60% busy.
- UEVR's sync mode in the profile is 2 (Very Late) and the rendering method 3; the 2026-11-05 lines above saying Early
  are out of date.
- The occasional start crash hit again (about 9 s after the injection, a 404 ms stall just before). A crash reporter
  window stays up afterwards and does not close on a plain close request.

- With the real headset (Virtual Desktop, 72 Hz), about 60 `Failed to initialize Framework on DirectX 12` lines in the
  first second are normal; "Got first valid poses" follows 2 s later. Only lines that go on and on mean no headset.
- Enter pressed every 10 s at the warning also presses CONTINUE on the main menu as soon as it shows: the menu widget is
  then gone before a search finds it. Check for the pawn (`SHCharacterPlay_BP_C`) after each Enter as well
  `[verified-live 2026-11-21, real headset, n=1]`.

- 2026-11-21 (real headset, Tefa watching): during a run the game's own window stayed on the "compiling shaders" screen, flickering
  rapidly, while the mod's log said the character was in play in the town. Do not judge a headset run by the flat window.

- 2026-11-22 (real headset, 31 menu starts): the occasional start crash came only with Window View's OpenXR layer on (8 in
  19 starts); with that layer switched off in the OpenXR implicit-layer list, 12 of 12 starts were clean. **Disproved
  2026-11-22:** with the layer off, 3 of 11 simulator menu starts still crashed (25-32 s after the launch, each after a
  ~400-480 ms stall line and "Scene state passed to FSceneView constructor is null"). The crash follows UEVR's Ghosting
  Fix setting (it keeps a scene state the game frees during that stall). With `VR_GhostingFix=false` in the UEVR profile's config.txt: 20 of 20 clean (2026-11-22 afternoon). With it on, expect about 1 start in 4 to crash; a crash
  leaves a CrashReportClient window per crash, close them before the next start. A clean start reaches the main menu
  in 67-75 s on the simulator.

- 2027-01-01: the bounce light (Lumen's screen probe gather) keeps three light pictures from frame to frame: the main one in half floats, the rough-surface shine and the light through thin things in the small 11/11/10-bit floats. With a long memory (r.Lumen.ScreenProbeGather.Temporal.MaxFramesAccumulated 64) the small format makes the settled light about 4 % darker than a fresh picture, so ground uncovered at once shows brighter for seconds. The memory of a picture is last frame's picture handed on, with no copy and no format check, so the format can be changed at the making calls. Seen only on the real headset, not the pretend one.
- 2027-01-01: a brightness reading taken in the first seconds after a load can be off by 3 of 255: wait about 20 s in play before comparing pictures.
- 2027-01-02: the VR view CAN be turned from a script with the real headset on the desk: the mod's own dev turn, a file `sh2vr_turn.txt` in the profile holding `<degrees> 0` (+ = right, read every half second; the file away = no turn). This replaces the 2026-12-22 line above for builds from b151 on. The camera manager's yaw does not show the turn: the view looks along the camera's yaw plus the file's degrees.
- 2027-01-02: the alley with the green station wagon, the garages and the tyres (outside the garage of the garage-door crawl): James at -6900 31250 95 by the connector's `player/position`; the camera's own yaw there was 120 after a jump from the room-after-garage save point (-8066 30840 105), so a turn of 180 looks down the alley. Wet asphalt. A jump onto -7300 30750 lands on a garage roof.
- 2027-01-02: the Lumen reflections keep their memory in half floats already (only the one-frame trace colour is in the small 11/11/10 format) and remember 32 frames (`r.Lumen.Reflections.Temporal.MaxFramesAccumulated`); the fog remembers about 10 (`r.VolumetricFog.HistoryWeight` 0.9).
- 2027-01-02: ground that comes into the picture starts about 1 of 255 darker for half a second with the full reflections on, peppered with black points in puddles; gone with `r.Lumen.Reflections.Allow 0`. Not changed by: the reflections' time blend, smoothing, size, fill-in samples, ray clamp, roughness limit, screen traces, the far-light store, the scene's light store, the fog's memory.
- 2027-01-02: the mod's frame burst (`sh2vr_eyeburst.txt`) gives at most 48 frames; a test cut off mid-run can leave `sh2vr_turn.txt` behind and the view stays turned: remove it.
- 2027-01-02: the mist lights itself from LAST frame's light grid (Lumen's translucency volume), so the strip of mist a head turn uncovers each frame starts at its own brightness and the fog's memory (`r.VolumetricFog.HistoryWeight` 0.9) holds it for about nine frames: upright stripes. `r.Lumen.TranslucencyVolume.Enable 0` removes them but makes the mist 30 % darker. `r.Lumen.TranslucencyVolume.Temporal.Jitter 0` with the fog's memory at 0.5 brings them to a quarter and leaves the mist calm in the open; under an overhang not checked.
- 2027-01-02: the wooden house with the window (James at -9738 31402 102, looking along yaw -93) and the little roof over the doorway after the fence (James at -8980 31482 107, yaw 131 to 161): two spots where light faults show (white upright bars on the room's inner walls while moving; a boiling pale patch in the dark doorway).
- 2027-01-02: one test run in thirteen the mod's view sway stopped by itself after two bursts: a run whose frames stop changing is thrown out.

## Tool ideas
- 2026-12-10: State-o-matiC should name the controller-disconnected box as its own state ("pad box up": numbers only, the widget's `IsVisible` through the connector, no picture) and every timing tool should refuse a reading taken with it up. Done the same day for the frame-time tool of the Silent Hill 2 notes (it dismisses the box with Enter and takes the reading again); the general State-o-matiC rule is still to write.
- 2026-11-22 (Tefa, after a headset crash in The Optimizer's tour): **State-o-matiC should see a crash**: a verdict "crashed" when the game's window is gone or hung AND an Unreal crash reporter (`CrashReportClient.exe`) window is up, or when the profile log's last lines carry the crash sign (`[Exception Handler]`), or a new `Saved/Crashes/UECC-*` folder appeared since the launch (this game writes it under `%LOCALAPPDATA%\SilentHill2\Saved\Crashes`; in 2 of 4 crashes the handler line was never written, the folder always was). A relaunch while that reporter window is still up failed: the game did not start in 3 minutes (12:57, the tour's first retry); close the reporter first.
- 2026-11-22: a menu-start counter (launch, Enter through the warning by the connector, stop at `MainMenuWidget_BP_C /Engine/Transient`, read the crash sign and the dump, console quit, repeat N times) was written as a one-off script; worth a `starts N` command in the mod's launcher or The Optimizer. UEVR writes a fresh log.txt per start: read it whole, not from the old size.
- 2026-11-21: The Optimizer (or the mod's launcher) should close a leftover crash reporter window before a relaunch.
- 2026-11-06: State-o-matiC should treat a UEVR plugin heartbeat in the profile log as 'alive' and not call the window frozen.
- The game can rewrite its own window setting to exclusive fullscreen 1920x1080 between launches (seen 2026-10-24,
  after the previous run was closed with the console `quit` command). Fix with the game closed, in
  `%LOCALAPPDATA%\SilentHill2\Saved\Config\Windows\GameUserSettings.ini`: `FullscreenMode=2`,
  `LastConfirmedFullscreenMode=2`, `PreferredFullscreenMode=2`, `ResolutionSizeX/Y=1280/720` (and the
  `LastUserConfirmed...` pair). Check the window measures 1280x720 before driving.
- Turning the headset off while UEVR is attached closes the game (the VR session is lost): finish the test first.

- 2026-12-22: a working "turn the view" for unattended real-headset runs (find what holds the view's yaw; the rotation offset is written back or not used).
- 2026-12-29: does the picture flash? record the window (obs-rec.py), then flashscan.py (each frame against its neighbours, 32 x 18 tiles) and snapscan.py (stretches of one clip compared); starts.py lists every start of a day with its length and what the crash guards logged. All in the project's dev-archive/recon/2026-12-29-b210-alone.
## Learned 2026-10-29

- Launch for a headset-less run: the exe with XR_RUNTIME_JSON = the OpenXR Simulator's json, SteamAppId and
  SteamGameId 2124490, `-windowed -ResX=1280 -ResY=720`. Then inject UEVR through the UEVR MCP (uevr_setup_game with
  the UEVR build's UEVRBackend.dll as backendDll, launchIfMissing false, skipPluginInstall true).
- UEVR injected that way could not load openxr_loader.dll ("Could not load openxr_loader.dll", no VR, and then the
  PRESS ANY BUTTON screens take no input). Fix: a copy of openxr_loader.dll from the UEVR build folder beside the
  game's exe (SHProto/Binaries/Win64). With it, hmd_active true, runtime OpenXR.
- The warning screen (PRESS ANY BUTTON TO CONTINUE) did not pass on Enter sent by PostMessage this time; the MCP's
  simulated pad A (uevr_input_gamepad a, 0.3 s) passed it at once. Use the pad.
- The main menu widget is created only once the warning has passed (search 'MainMenuWidget_BP_C /Engine/Transient').
  ContinueGame(Movie=null, NonSkippableLen=0) on it loads the save in about a minute; the pawn appears first, the
  PRESS ANY BUTTON TO PLAY screen then wants the pad A too.
- The game's own pad table (vanilla; the rebinding save holds "None"): A interact, B dodge/cancel/skip, X reload,
  Y healing, LB sprint, RB quick turn, LT aim, RT fire/melee, right stick click flashlight, BACK inventory, START
  pause menu, d-pad up map, d-pad left/down/right pistol/shotgun/rifle, left stick click nothing. Read live from the
  RebindableInput object's BindingList (objects of class /Script/InputRebinding.RebindableInput).
- Menu-open signals: the gameplay menu widget (inventory, map, memos) answers HasAnyUserFocus() true while open;
  the pause menu widget (InGameMenuWidget_BP_C) exists only while open.
- With the game in a window the main window handle measured 1744x54 at 100,100 right after launch (an odd handle);
  the backbuffer is 1920x1080 regardless. Not sorted out.
- 2026-10-29: the warning screen takes the pad A only while the game window is IN FRONT (bring it forward first);
  the MCP's pad press did nothing with another window in front, twice. Weapons by function: the weapon manager
  (Combat's SHWeaponManageCmbSubcomp) RequestEquipWeapon(row, Instant) with rows "Pistol", "Shotgun", "Rifle",
  "IronPipe" (the melee rows follow GetLastUsedMeleeWeapon); RequestUnequipWeapon(Instant) empties the hands
  (GetEquippedWeaponName then reads "None"). All proven live.
- 2026-10-29: the game polls the pad (and so a UEVR plugin's XInput callback runs) only after UEVR has "spoofed a
  gamepad connection", which happens at the first VR CONTROLLER input (a simulated trigger pull does it); the MCP's
  pad presses pass screens before that, but a plugin never sees a poll until then. Pull a trigger once after loading.
- 2026-10-29: the map (d-pad up) is the MenuSectionMap_Widget_C widget: IsVisible() true only while the map is open;
  the gameplay menu widget reports no focus for it. The focus script sh2_front.ps1 (recon/2026-10-29-buttons in the
  game repo) needs AttachThreadInput to take the foreground reliably.

## Learned 2026-10-31

- The Continue save stands right at a save point: the pad A after the load (meant for PRESS ANY BUTTON TO PLAY) opens the
  save menu, and a second A can write a save into an empty slot. After ContinueGame, pull a VR trigger instead; the play
  prompt passes by itself. Never press A after the load.
- Escape sent to the game window (PostMessage WM_KEYDOWN) closes the save menu when the pad's back does not reach it.
- The UEVR MCP's simulated pad is applied to the game AFTER a UEVR plugin's XInput callback: a plugin's button rewrites
  (X -> B in menus and so on) cannot be tested with it; its B goes straight to the game.
- The weapon manager's RequestEquipWeapon fails (false) while the save menu is open.
- The map (d-pad up) is a 3D item: pawn.Items.ItemExecutive is a Map_ItemInvestigationExe_BP_C, its ItemContext an
  SHItemBase whose Mesh (a SkeletalMeshComponent) is what a VR script holds and moves.
- The save point's menu widget (GameplaySaveMenu_Widget_C) answers IsVisible() false while closed, true while open.
- Window: the game rewrites ResolutionSizeX/Y and the GFXSettings Resolution back to 1920x1080 by itself (still
  Windowed); -ResX/-ResY on the command line do not hold either. The window measured 1936x1119 every launch.
- With the 21 Sacraments stutter patch installed (an ASI loader beside the exe), F8 toggles that patch: do not send F8.
- 2026-10-31: with UEVR (swap controllers off) the Quest 3 face buttons reach the game as: Quest A = pad A, Quest X =
  pad B (the game's Cancel / back / dodge), Quest B = pad X (the game's reload), Quest Y = pad Y. Seen in the headset.

## Learned 2026-11-02
- On the simulator with UEVR injected through the MCP: the warning's PRESS ANY BUTTON took a plain Enter key press (pad A
  through the MCP did nothing this time, window in front); Enter on CONTINUE, about 90 s of loading, Enter at PRESS ANY
  BUTTON TO PLAY. The prompt appears only some seconds after the warning text: a press before it is lost.
- The window title is "Silent Hill 2" followed by two spaces.
- The MCP's own Lua state finds objects (`uevr.api.find_uobject(full name)`, a dot not a colon) but cannot call their
  functions; a per-frame job (reading bones) belongs in a real UEVR Lua script. The player's body mesh is CharacterMesh0.

## Learned 2026-11-05

- The mod's own launcher starts a headset-less run in one step: `SH2VR.exe play --sim` (Steam must be running) installs, starts the game with the OpenXR Simulator and the Steam ids, and loads UEVR 8 s after the window shows; no UEVR MCP setup call is needed (its plugin is already in the profile).
- After a reinstall the first start compiles shaders: the screen stays black for about a minute and presses are lost. Then Enter passes the warning, and the main menu's ContinueGame loads the save.
- The game plays with no InputRebinding.sav and does not write a new one.
- Each long gun's mesh has a `Holder_L` socket: the game's own left-hand spot (on the shotgun it sits on the pump, bone_forearm); the game's IK puts the body's left hand exactly there.
- The weapon manager's RequestEquipWeapon takes positional arguments through the MCP (`["Shotgun", true]`); named ones return false. It also returns false when that gun is already in hand.
- The MCP's held left trigger does not make the game aim while the mod runs (IsInRangedAim stays false), and SHDebug_Character_Combat_ForceRangedAim does nothing in this build.
- For a dev run with a freshly built plugin, start the exe directly (XR_RUNTIME_JSON + the Steam ids) and then `SH2VR.exe attach`: `play` would put the package's own plugin back first.

## Learned 2026-11-05 (evening)

- The UEVR MCP connector plugin (uevr_mcp.dll 1.0.0) in the profile's plugins folder costs about 7 ms per frame (it
  rewrites a crash-breadcrumb file several times a frame). Keep it out of the profile; copy it in only for a run that
  needs it, and out again. Measured on the simulator: 19 ms with it, 12-13 ms without, A/B/A.
- UEVR's VR_SynchronizationMode is where in the frame it waits for the headset (0 Early / 1 Late / 2 Very Late), not
  on/off. Early measured 1.8 ms faster than Very Late here (n=2 each) and is the setting in the profile now.
- Driving without the connector, by keys: find the game window from the process (FindWindow by the title returned
  nothing), post Enter at the warning, Enter on CONTINUE (first item), wait about 95 s, Enter at PRESS ANY BUTTON TO
  PLAY. Done four times today. The mod's launcher `play --sim --no-install` starts the game with the installed plugin.
- Never attach the ghidrust debugger connector to the live game: its debug attach froze every thread and its detach
  left them frozen; only stopping the connector's own process freed the game (it survived). Sample waits with the game
  repo's waitstacks.py instead (suspends one thread for well under a millisecond).
- The graphics card's load (nvidia-smi) and the plugin's `alive:` heartbeat line are enough to judge a frame-time
  change; the simulator's status file reports a constant 11.1 ms, not a measurement.

## Learned 2026-11-10 (measuring performance with nobody in the headset)
- The Quest 3 through Virtual Desktop asks this game for 2688 x 2880 per eye. The OpenXR Simulator cannot go wider than
  4096 in total: at that size VR silently does not start and the game runs flat (the plugin's heartbeat says
  `headset off`). Use 2048 x 2194 per eye and raise `r.ScreenPercentage` to 131 to load the card as the headset does.
- After CONTINUE the "press any button to play" screen can still be up when the script thinks it is in gameplay (the world
  is drawn behind it, so frame times react to settings): press Enter a second time ~12 s later, and look once.
- The game's graphics choices live in GameUserSettings.ini, in the `GFXSettings` line: `Adv_Supersampling` (0 off, 4 DLSS),
  `Adv_DLSSQuality` (3 = Quality, the engine then runs r.ScreenPercentage 66.7), `AdvQualityIsCustom`. The game can reset
  them by itself: compare with a backup when the frame rate is suddenly worse.
- Live values without the connector: the plugin (b004+) applies `name value` lines from `sh2vr_devcvars.txt` in the profile
  and logs each value before and after; `cvar_ab.py` in the mod's repo does A/B/A with it.
- UEVR's AFW build (2026-11-10): the frame warp runs only with `VR_RenderingMethod=3` in the profile's config.txt (0 Native
  Stereo, 1 Synchronized, 2 Alternating, 3 Alternate Framewarp) AND the game's DLSS on. With 3 the simulator's "left eye"
  screenshot is one eye (with 0 it is both eyes squeezed into one crop). F toggles the torch (by PostMessage to the window).
- Switching rendering steps off one after another (`waterfall.py` in the mod's repo) gives a per-step cost without a trace
  tool; Nsight's GPU trace cannot attach to a game it did not start.


## Learned 2026-11-11

- The plugin looked for the crosshair class once a second at the main menu, where it is not loaded: about 20 ms a second (a hitch). It now looks only in play. A class that is not loaded costs a full object search each time it is asked for.
- `SH2VR.exe play --sim` from a freshly packed release folder is a quick smoke test of a package: the heartbeat line in the profile log must say "headset on".
- `run-sim.ps1 <label>` (the game repo, dev-archive/tools/optimiser) still works end to end: about 4 minutes, leaves the game running; close it by its window.

## Learned 2026-11-12

- Real headset (Quest 3, Virtual Desktop): with UEVR's `VR_RenderingMethod=3` (alternate-eye warp) the game crashed about 10 s after the injection (`AFR swapchains not created` over and over in the UEVR log, then an access violation); with 0 it started normally. n=1 each. The simulator ran 3 without it.
- `SH2VR.exe play --no-install` from the package folder starts the game through Steam and injects by itself for a real-headset run too; it returns once UEVR is loaded.

## Learned 2026-11-12 (evening)

- New Game from the main menu by keys: Down + Enter (New Game), Down four times + Enter (Start Game), about 30 s of
  loading, Enter at PRESS ANY BUTTON TO PLAY; the opening cutscene (3 min 46 s) starts at once. New Game did not
  replace the Continue save; copy the save folder away first anyway and put it back after.
- The game's own "in a cutscene" answer: SHCharacterStatics.IsCharacterInCutscene(pawn) (true for the whole opening
  cutscene, false in play).
- UEVR's VR_2DScreenMode must not be set from the engine tick (the game thread): the game died at once. Set from
  another thread it switches both ways without trouble.
- After a crash the Unreal crash window (CrashReportClient) keeps the plugin file locked until it is closed.
- The OpenXR Simulator records flicker incidents by itself (its flicker_incidents folder, one folder per session,
  incident.json says why): read those after a run before asking anyone what they saw.

## Learned 2026-11-12

- A blind key route (Enter, Down, Enter ...) can lose its first Enter on the warning screen: every later key then lands one step off and the main menu opens CREDITS instead of NEW GAME. Check the picture before each key: the warning has a white code square at the lower middle; the marked menu line has a red bar (CONTINUE first); the New Game settings page has a red START GAME bar. With the VR injector the window draws the menu in its upper two thirds, plain it fills the window.
- New Game from the main menu: Down, Enter, then Down x4 to START GAME, Enter, about 32 s of loading, Enter at PRESS ANY BUTTON TO PLAY: the opening cutscene starts at once and runs about 3 min 40 s (first picture about 11 s in). New Game does not replace the Continue save.
- The plain game (no injector) starts straight from its exe with SteamAppId and SteamGameId 2124490 in the environment and -windowed.

## Learned 2026-11-13

- James's body (CharacterMesh0): 388 bones; `head_bn` 15, `eye_r` 17, `eye_l` 22, `eye_Rt` 52, `eye_Lt` 53. Material
  slot 10 is the eyeballs (`CH_James_Eyes`). At a cutscene's start the game builds `<that slot's material>_Animated`
  for it natively (no Blueprint call): whatever sits in the slot then is what the cutscene's eyes are made from.
- The cutscene signals the game sends: `CutscenePlayer.OnLevelSequencePlay`, `PlayerController.ClientSetCinematicMode`,
  the sequence's Director BP entry point (opening: `C001_MS_Parking_Toilet`).
- jbusfield's profile switch `fix_no_raytracing_visual_glitches` toggles ray tracing on/off every
  `fix_visual_glitch_seconds` (10): the picture dips darker that often. Ray tracing on removes the need for it.
- The UEVR connector's Lua cannot call functions; `uevr_batch` with `call_method` + `args` can (e.g. `GetBoneName`
  with `BoneIndex`, `HideBoneByName`).
- A screen-area recording (ffmpeg gdigrab with a window title) films whatever overlaps the window; record the
  window itself (OBS window capture, or PrintWindow).

## Learned 2026-11-13 (the frame warp on the real headset)

- UEVR's alternate-eye frame warp (`VR_RenderingMethod` 3) must be switched on AFTER the start: started with 3 it crashes
  on Virtual Desktop; set to 3 once the picture is up (the connector's set_vr_setting with key/value, or the mod's own
  step from build b015) it runs. Keep 0 in config.txt.
- Virtual Desktop writes its own OpenXR log in its ProgramData folder (`OpenXR.log`): every refused call is a line
  `xr<Call> failed with XR_ERROR_...`. It is rewritten at every start: copy it right after a run that went wrong.
- The connector's `uevr_exec_command quit` closes the game cleanly in about 10 s; the injector window stays and must be
  closed too (two were found running after two runs).
- From the Steam launch the warning screen is up after about 75 s; Enter (connector key tap) passes the warning, Enter on
  CONTINUE, about 45 s of loading, Enter at PRESS ANY BUTTON TO PLAY. Done three times in a row with a look before each.
- With nobody wearing the headset (lying connected through Virtual Desktop) the game keeps drawing: frame times can be
  measured on the real headset's size without a person.
- The plugin's heartbeat (`alive: frame N, X ms avg`) every 5 s is enough for A/B work: skip the first reading after a
  change. Ray tracing's cost sits mostly in the reflections (`r.Lumen.Reflections.HardwareRayTracing`).
- 2026-11-13: the warp's debug view (green = what it treats as moving) is the UEVR menu's "Debug Framewarp" tick or
  Numpad 6 as a real key press (GetAsyncKeyState); beta 6 has no setting by that name to set from outside, and the
  tint shows only in the headset, never in the desktop window.
- 2026-11-13: the warp's moving-object settings (`VR_AFW_FixObjectMotionRange`, `...FixObjectMotionVector`) changed
  nothing visible in this game, live or after a restart.
- 2026-11-13 (Tefa): cutscenes are skipped by HOLDING the pad's B (Quest controller: X, which the VR layer passes to the
  game as pad B).
- 2026-11-13: the plugin's heartbeat says `headset off` when the Quest is asleep or Virtual Desktop is not streaming;
  the game then runs flat and its menus take no input: wake and connect the headset before the launch.
- 2026-11-13: with the warp's debug tint on, only the frames the warp MAKES UP are tinted; a recording then shows
  drawn and made-up frames alternating, and a run of tinted frames is the game stalling (no new frame drawn).
- 2026-11-13: who steers James, readable with the connector: `IsCharacterInCutscene` (cutscenes, and the window vault),
  the controller's `IsMoveInputIgnored` (load-in), the pawn's `bIsLocalViewTarget` false (memory spots, squeezes; the
  camera on `SHCameraAnimationExecutive`), `CharacterMovement.MovementMode` 6 custom + `Traversal.CurrentlyPlayingTraversal`
  (squeezes). `IsPlayingRootMotion` reads true while simply walking.

## Learned 2026-11-15 (simulator, the mod's launcher)

- A start from the 0.1.2 launcher folder crashed right after the injection (access violation, stack in the game and the
  injector only); the 0.1.1 folder's start ran. Use the 0.1.1 folder until that is explained.
- The UEVR connector's screenshot answers as text (base64); the OpenXR Simulator's own capture tool returns a picture
  of both eyes plus where the flat screen floats: use that one for looking.
- The connector's `quit` console command closed the game cleanly in 9 s; no injector window was left this time.
- New Game, START GAME and the opening cutscene did not change the save folder (checked by comparing every file).
- 2026-11-15 (later): correction to the line above: the 0.1.1 and 0.1.2 folders inject byte-identical UEVR; the start crash is an occasional one (4 times since 11-12, 22-25 s after the start). Either folder is fine; start again after it.

## Learned 2026-11-18

- Continue loads the newest save by its slot file. No reflected function loads a chosen slot (the save manager shows
  none). To start an unattended run somewhere else: with the game closed, back up the save folder, copy the wanted
  slot file over the newest slot file, run, then put the folder back and compare it by hash.
- A Continue save standing among enemies ends an unattended run within a minute (the character dies, the camera
  moves several metres): check where the newest save stands before driving from it. The prison armory save is calm
  and has every weapon.
- The weapon manager's RequestEquipWeapon("Pistol", true) answered true in the armory but a melee weapon was in hand
  afterwards (the plugin reported melee). Read GetEquippedWeaponName after asking; not followed up.
- The OpenXR Simulator's pose sweep (a slow head sway) works while the game plays and makes every frame's eye place
  different, which per-frame matching needs; switch it off before closing.
- Hand poses sent to the simulator are taken about 35 times a second: a swung hand moves in small jumps.
- One start in five died about 22 s in with an access violation in the game's own code (the known occasional start
  crash with UEVR); the next start was fine. A crash reporter window stays up: close it before relaunching.


## Learned 2026-11-19 (simulator, VR Bench playing the hands)

- With VR Bench switched on, the hand file left by the last run (even another game's) is still obeyed: the simulator's
  own controller presses then never reach the game. PRESS ANY BUTTON TO PLAY does not pass (the eyes stay black, a dark
  panel with a small white mark at its lower right), the pawn exists, and the game refuses every weapon. Take VR
  Bench's input file away before the start (the mod repo's `toplay.sh` does), or press with VR Bench itself.
- That prompt passes on one VR trigger pull; Enter and the connector's pad B did not pass it. Extra Enter presses while
  it is up do nothing useful.
- The game's own window shows only the left two thirds of the floating menu panel in VR: the main menu's CONTINUE (a
  red bar) is visible in it, a prompt at the panel's lower right is not. The OpenXR Simulator's capture shows it all.
- The main menu has a LOAD GAME line under NEW GAME: a way to start from a chosen save (not recorded as a route yet).
- Weapons with VR Bench: the mod's holster spots are measured from the headset (default head 0, 1.7, 0): the right hand
  at the right shoulder spot (0.15, 1.60, 0.10 in the room) with a 0.4 s right grip draws the shotgun; the same again
  puts it back. A right hand resting at (0.15, 1.30, -0.20) counts as "in the right hip spot" (12 cm): never close
  the right grip there unless a pistol draw is meant.
- Two hands on a long gun with VR Bench: right controller level at (0.15, 1.30, -0.20), left at (0.13, 1.32, -0.58),
  then close the left grip (the press edge starts it; the log says "TWO HANDS", 33 cm, 19 degrees off the barrel).
- The held gun's turn against the hand is readable through the connector: the weapon actor's `Mesh` component
  (SkeletalMeshComponent), field `RelativeRotation`; in one hand the shotgun reads pitch 0, yaw -115, roll 180.
- The connector's web address for one value: `/api/explorer/field?address=<0x...>&fieldName=<name>`; a search:
  `/api/explorer/search?query=<text>&limit=<n>`.
- DLSS Balanced from the start (set in the game's settings file) runs normally with the frame warp on; `r.ScreenPercentage`
  then reads 58 (Quality: 66.7).
- The start crash about 20 s after the injection came 2 times in 5 starts; the injector's last log line is `Scene state
  passed to FSceneView constructor is null`. Close the crash reporter window, start again.
- `quit` through the connector closed the game cleanly every time (about 10 s), no injector window left.

## Learned 2026-11-21 (simulator, a frame-time test)

- `SH2VR.exe play --sim --no-install` must be the RELEASE folder's copy (it has `uevr\` beside it). The copy in the
  game repo's `dev-archive/launcher/build/Release/` has no `uevr\`: it says "UEVR file missing ... openxr_loader.dll"
  and the game comes up flat with nothing injected. Close that one by its window.
- Swap the save BEFORE the launch (`saveswap.py start 3` for the armory, game closed); `end` after the game closes.
- The early start crash (about 10 to 25 s after UEVR loads, the injector's last line "Scene state passed to
  FSceneView constructor is null") hit 1 of 1 starts today; it needs no input to happen. Close the crash dialog, put
  the saves back, start again.

## Tool ideas
- 2026-11-19: a recorded route for LOAD GAME (choose a save by number) would replace swapping save files.
- 2026-11-19: VR Bench's `start` should clear the last run's hand file by itself (raised for the Keeper).

## Learned 2026-11-22 (evening, simulator and real headset)

- "Your controller has been disconnected" comes up on the simulator when its hands are moved far or parked low. Enter
  hides the box and leaves the pause menu (RESUME highlighted). The pause menu did not close on Enter or on the
  connector's pad A (the game window was not in front); calling `ReturnToGame()` on the live
  `InGameMenuWidget_BP_C /Engine/Transient...` object closes it at once `[verified-live 2026-11-22, n=3]`.
  A test that records the picture must check it is moving first: a batch was once measured on this paused screen.
- Full-size pictures of what the headset gets: the simulator's own captures are 160 px wide, but its window can be
  made 3440 x 1440 and kept on top; each eye is then 1712 x 1381 on screen and the screen can be recorded at 60 a
  second (the mod's `dev-archive/recon/2026-11-22-hands-lines-shimmer-fog/` scripts).
- The simulator moves a hand only 20-34 times a second (jumps of a few cm): harsher than a real hand.
- Starts into play this evening: 7 of 7 on the simulator, 2 of 2 on the real headset, 100-116 s each.
- The UEVR profile's config.txt holds the mod's live switches after every quit (`VR_GhostingFix=true`,
  `VR_RenderingMethod=3`); both must be put back (false, 0) before the next start.
- Engine values read in play: `r.NGX.DLSS.Preset` 5, `r.ScreenPercentage` 58, `r.Tonemapper.Sharpen` 0.25,
  `r.ViewTextureMipBias.Offset` -0.3, `r.VolumetricFog.GridPixelSize` 8, `GridSizeZ` 148, `HistoryWeight` 0.9,
  `r.Tonemapper.GrainQuantization` 1, `r.FilmGrain` 0, the eye pictures 8 bits a colour.

## Tool ideas (2026-11-22)
- Menu-o-matiC / State-o-matiC: a "paused or a box is up" verdict for this game (the pause widget exists and is
  visible, or the picture stopped changing) before any recording test.
- A `sim-fullsize` helper in the toolkit: window on top at full size, record N seconds, give back per-eye frames.

- 2026-11-22 (late): save slots by place: 0 and 1 the town start, 2 the first encounter (the plank), 3, 4 and 6 the
  prison gun room (every weapon), 5 the room after the garage. A launcher that swaps one slot over all the others
  makes the other saves look gone while the game runs; they come back when it closes.
- The traversal-stutter fix mod (a version.dll loader with a script) is installed and on; stalls of 115-170 ms still
  come about every 80 s while running around the town (33 in 45 minutes).
- The game shows a red edge on the picture after a hit (its hurt effect).

## Learned 2026-12-03 (simulator, an unattended run in the town)

- An enemy on demand: the town start has none, but the spawners are loaded (objects of class `/Script/Mai.MaiSpawner`,
  e.g. `LyingFigure_SP_FW_C`). `Spawn()` on one makes its figure at the spawner's own place, hidden and asleep; on the
  figure (`GetSpawnedActor`): `SetActorHiddenInGame(false)`, `SetActorTickEnabled(true)`, `SetActorEnableCollision(true)`,
  `K2_SetActorLocation` (z about the pawn's), `EnableActor()`, and `EnableBehaviorTree()` on its controller. It then
  walks its patrol at about 1.1 m/s and did not attack. The spawner cannot be moved; `Despawn` did not remove the figure;
  `MoveToLocation` on its controller moves nothing.
- God mode: `SHDebug_Character_Health_GodMode` on the pawn's `Health` component (a toggle; the console's `god` does
  nothing). The call answers; whether a hit is ignored was not seen.
- The game's functions take object and struct arguments through the connector, but NOT a class argument
  ("Unsupported property type: ClassProperty"): actors cannot be spawned by class that way; use the spawners.
- Paused without knowing: `GameplayStatics.IsGamePaused(pawn)` says it. The "controller disconnected" box comes back
  after head turns on the simulator; a plain Enter IN PLAY also pauses, with no pause-menu object to close. Order that
  works: `ReturnToGame()` on the pause menu if there is one, else `SetGamePaused(pawn, false)`. Never press Enter
  "to be safe" in play. A paused game still draws: frozen enemies and identical frames are the sign.
- While paused the simulator's eye is the game's own camera, 1.45 m behind James, with no hands: a different picture
  from play.
- Turning the simulator's head turns James's body with it (the pawn's yaw follows).
- The hurt red in play is a post-process material owned by the pawn's `Health` component (parent
  `PostprocessingDamage_Heavy`); the inventory's red border is a separate widget set.
- The warp's "moving" bar is one number for every distance: a walker at 6 to 7 m is under it on the simulator (clean
  made-up pictures), within about 4 m it is over it.

## Tool ideas (2026-12-03)
- State-o-matiC: a "paused" verdict for this game from `IsGamePaused` (asked for 2026-11-22 too).
- The live checker should be able to take a game that is already running (this game is started by its own launcher).
- A `mark made-up frames` switch in the mod's after-the-warp pass (one number in its settings file) instead of a
  hand-edited shader file: every warp test needs it.

## Learned 2026-12-03 (later, simulator)

- Correction to the lines above: the woken Lying Figure DOES attack. Left alone it walked up to James and killed him
  within about four minutes, and `SHDebug_Character_Health_GodMode` called once did not protect him. Park the figure
  far away (40 m) whenever it is not being filmed.
- The death screen ("YOU DIED, press any button to play") passes on a VR trigger pull, not on Enter. The player object
  still answers while it is up. The reload puts James about 1.8 m from the save's spot.
- A screen recording of the simulator's window is only as good as the screen: a minimised window or a window switcher
  over it records the desktop. Check the window's size before every recording.

## Learned 2026-12-03

- The town start (save slot 0) has no enemies, but their spawners are loaded: a Lying Figure can be woken and placed anywhere
  (the spawner's Spawn, then show, tick, collision, EnableActor and the controller's EnableBehaviorTree). Placed a few
  metres from James it walks slowly, sometimes towards him, sometimes away, about 0.4 to 0.8 m in a second. Left alone
  it walks up to James and kills him: park it far off between tests. Placed on the bench beside the road it stands still.
- A reload at the town start puts James about 1.8 m from where he stood before. For a repeatable view put him back on
  one spot (K2_SetActorLocation on the pawn works in play).
- On the OpenXR Simulator the view can be turned with the simulator's head yaw; James's own rotation stays 0. Hand
  places sent to the simulator are in its own room, not relative to the head: with the head turned 90 degrees left, x is
  still left / right in the view and z = -0.42 is in front of the face.
- The "controller disconnected" box comes up now and then after simulated hand moves or head turns and pauses the game:
  ask GameplayStatics.IsGamePaused before every measurement.
- The connector's /api/player answers {"pawn": {"address", "class"}}: the field is "class", not "className" (the object
  search answers "className").
- The console command quit through the connector (/api/console/command) closes the game cleanly within a few seconds.

## Tool ideas
- 2026-12-03: a "stage" step for measurement scripts: put the pawn on a named spot and turn the simulator's head before
  every series, so a reload cannot move the scene under a comparison.

## Learned 2026-12-03 (late: frame rate without the frame warp)

- Switching Lumen's bounce light off (`r.Lumen.DiffuseIndirect.Allow 0`) is the largest single saving (about a quarter
  of the frame) and looks right in the prison, but under open sky the whole fog disappears: the fog is lit by it.
  The main menu scene goes too bright with it off. Never switch it off everywhere.
- The game's weather controller is `AtmospheresCtrl_C` (found by the static `PostprocessingCtrlActor.GetAtmosphereController`);
  it owns the sky light and the fog and puts values written to them straight back (`SetIntensity` on its sky light,
  `SetVolumetricFogEmissive` on its fog: no effect). `r.SkylightIntensityMultiplier` does nothing here either.
- Its fog component tells places apart: `VolumetricFogExtinctionScale` 2.32 at the town start, 0.29 in the prison gun room.
- The flashlight is `Flashlight_BP_C` (a `SHFlashlight`): `LightMain`, `VeryCloseSpotlight`, `CloseLight`, `BackLight`.
  The game writes their brightness itself (a fade-in when it comes on, a flicker near monsters): a value set once is
  gone within minutes. `SetCastShadows(false)` on `LightMain` stays. The town start save has no flashlight yet.
- `r.ScreenPercentage` written at start is put back to the DLSS level's own value; set it once in play.
- Frame-time readings on PRESS ANY BUTTON TO PLAY look plausible and are not gameplay: reach play with `toplay.py`
  (the mod repo's recon folder of 2026-12-03b) and take one look. Importing `toplay` as a module runs it.
- A one-setting-at-a-time sweep drifted by 3 ms over ten minutes with every value back: trust A/B/A only.
- The simulator's frame time read about 10% better than the real headset in the same room (2026-12-03).
- Tool idea: `toplay.py` needs a main guard and a "stop at the main menu" option.
- 2026-12-04: `r.Lumen.ScreenProbeGather 0` and `r.Lumen.IrradianceFieldGather 1` crash the game at once. Never set them.
- 2026-12-04: almost every lamp in the prison has a designer's draw distance of 5 to 20 m (`MaxDrawDistance` on the
  light); `r.LightMaxDrawDistanceScale` scales them all (0.05 switches a room's lamps off, 3 costs about 0.5 ms).
- 2026-12-04: moving James with `K2_SetActorLocation` by a guessed offset lands him inside walls; a line trace first.
- 2026-12-04: a sweep of 55 engine settings in a foggy yard found nothing over 0.3 ms except the bounce light (3.5 ms),
  the fog's depth slices (`r.VolumetricFog.GridSizeZ` 148 -> 96, 1 ms) and hardware ray tracing (+2 ms when on).
- 2026-12-04: after a crash the game leaves `CrashReportClient.exe` (close its window) and sometimes an orphan
  `crashpad_handler.exe`; the next start works with them gone.

## Learned 2026-12-04 (simulator with VR Bench: the button layer and the holster spots by the robot)

- With VR Bench switched on for the game (`vrbench.py start <the game's exe>`), the simulator's pretend controllers
  reach the VR mod's button layer and its hands can be put anywhere: hand poses, grips, triggers, face buttons, the
  menu button. Without it the mod's pad hook is never polled on the simulator.
- A grab at a body spot by the robot: put the hand into the spot FIRST, press the grip in a second step (0.5 s later).
  Hand and grip written in one step: the press is seen a frame before the hand arrives and the grab is missed.
- The left controller's menu button reaches the game's pad as ONE short START pulse (about 16 ms) at the moment the
  button is LET GO after a short press, and as nothing after a press of about 0.6 s; the injector's own action
  (`/actions/default/in/SystemButton`) is down for as long as the button is.
- The pause menu's widget class (`InGameMenuWidget_BP_C`) is unloaded some seconds after the menu closes and loaded at
  another address at the next pause: never keep its address. The widget itself lingers after closing (10 s to a
  minute) and answers `IsInViewport()` false while it lingers, true while the menu is on screen.
- Save slot 3 (the prison gun room) has the flashlight, every weapon, the health drink and the syringe; the town start
  has no flashlight yet (the equipment list holds the radio only).
- A component placed on a controller or the head by the injector's attachment reads its OLD place through the
  connector (the placement is applied for the picture and taken back): judge by the picture, not by the read.
- The game's own ammo read-out is the widget `RangedWeaponDetails_Widget_C` in its HUD (rounds in the gun | rounds
  carried), shown only in the aim stance. A second copy made with the widget library draws nothing until its
  `OwnerCharacterPlay` is set and `ProcessEquippedWeaponModifiedEvent(the weapon manager)` is called; it hides itself
  after its `NotificationTime` (2 s).
- A lookup of an object by its full name that FAILS walks every object: about 85 ms with 185,000 objects. Never in a
  per-frame check. A native parent class lists the instances of its blueprint children (the pause menu:
  `SHInGameMenuWidget`).
- With VR Bench on, the game's "Your controller has been disconnected" box can come up by itself and pause the game:
  keep VR Bench off for frame-time sweeps, and check for the pause after a sweep.
- The volumetric fog costs about 3.4 ms of a 16 ms frame in the street and about 1 ms in the prison gun room
  (simulator, 4096 x 2240).

## Learned 2026-12-05 (simulator: the two eyes' light)

- Continue loads the slot the game last used, not the newest slot file: with a prison save loaded the night before, the
  town save copied over the newest slot still gave the prison. The town save copied over every slot (all backed up
  first) gave the town.
- Both eyes can be compared on the simulator from its own capture (both eyes side by side). Far things sit 0.2425 of
  one eye's width further left in the right eye's picture than in the left's (the simulator's field of view).
- With both eyes drawn in one frame, a load or a jump of the player of 60 m or more leaves one eye lit differently
  (brighter with brighter fog, or dark near the ground) and it does not heal by itself. `r.AOGlobalDistanceFieldForceFullUpdate 1`
  for a moment, then `r.Lumen.RadianceCache.ForceFullUpdate 1` for a moment, levels them. Before any picture
  comparison between the eyes, or after moving the player by `K2_SetActorLocation`, do that first.
- A jump of 240 m by `K2_SetActorLocation` and back is safe at the town start (the player does not die) and is the
  quick way to make that fault on purpose.
- `r.Lumen.ScreenProbeGather.GatherOctahedronResolutionScale 2` makes the whole scene several times brighter;
  `r.Lumen.ScreenProbeGather.IntegrationTileClassification 0` makes it nearly black. Neither crashes.
- The console's `ShowFlag.*` settings and `r.PostProcessing.DisableMaterials` change nothing in this build.
- The game does not start under Nsight's capture launcher (it hangs with no window); PIX cannot attach to a game it
  did not start.
- The UEVR connector's list of console settings (`/api/console/cvars`) answers with an error in this game; ask for a
  setting by its full name instead.

## Tool ideas (2026-12-05)
- The save-swap tool should write the wanted slot over every slot (or find the slot Continue will take).
- A `stage` step that levels the two eyes' light (the two refreshes above) before any measurement that compares eyes.


## Learned 2026-12-05 (evening: DLSS per eye, the double picture, the restroom mirror)

- The game runs DLSS as two features, one per eye, two evaluates a frame (each eye its own history), with the injector's
  native stereo fix on or off. Colour and depth are the double-wide inner picture (right eye at x = one eye's inner width),
  motion vectors a full-size texture per eye, the output a texture per eye written at 0,0. A size change re-creates both.
- The double picture in the main menu restroom (real headset, Godlike, lean back and left) stays with DLSS OFF at the same
  inner size: it is not DLSS. It shows after every start and sometimes clears by itself minutes in. The pretend headset
  (2048 x 2194 per eye) never shows it.
- The restroom's mirror over the sinks is a fake mirror: actor `FakeToiletMirror_B_C_0`, component `SHFakeMirrorComponent`
  (a scene capture into `FakeMirrorRT`), captured by the game's own code: `Deactivate` and tick off do not stop it. Its
  `TextureTarget` set to null stops it (the mirror then draws the engine's missing-texture pink); `SetActorHiddenInGame`
  hides it. In the left eye it shows a picture that moves with the head.
- Enter posted at the warning screen can land on CONTINUE and load the save: to stop at the main menu, let the person
  press at the warning, or post one Enter and check before any second key.
- `r.TemporalAASamples` does not stop DLSS's jitter (the DLSS plugin keeps its own sequence).

## Tool ideas (2026-12-05 evening)
- A "show me the eye" dump: one eye's final picture saved to a file on a key or a file trigger, so faults only the real
  headset shows (the double picture) can be looked at by the session, not only described.

## Learned 2026-12-09 (pretend headset, b063/b064)
- Back to the main menu from play by keys through the connector (`/api/input/key`): Escape (pause: RESUME, LOAD, SETTINGS, TUTORIAL, MAIN MENU, EXIT GAME), Down x4 to MAIN MENU, Enter, a box "quit to main menu? unsaved progress will be lost" with NO marked: Left to YES, Enter. About 30 s later the main menu; Enter on CONTINUE; about 40 s; Enter at PRESS ANY BUTTON TO PLAY. A script for it: the mod repo's `dev-archive/recon/2026-12-09b-shared-map-live/reload.py`.
- The console's `RestartLevel` does nothing visible here (James stayed put, nothing reloaded).
- Teleporting James 100 m along +X from the town start's road leaves the map: a black void with only the hands lit. 8 m steps to 80 m stay on the road.
- A "Your controller has been disconnected" box can come up on the pretend headset during scripted moves and pauses the game; Enter clears it. Look at a picture before trusting a measurement.
- `tasklist` in its table form cuts image names at 25 letters ("SHProto-Win64-Shipping.ex"): a script that looks for the full name there never finds the game. Use `/FO CSV`.
- The console `quit` through the connector closes the game cleanly (no crash folder).

## Learned 2026-12-09 / 2026-12-10 (pretend headset, then worn)

- Vaults, crawls and squeezes are actors of class `/Script/SHProto.SHTraversalBase` (`Obstacle_Base_Vault_BP_C`,
  `Obstacle_Base_Crawl_BP_C`, `Obstacle_Base_Squeeze_BP_C`); each has a `TraversalObstacleComponent` with `Type`
  (1 crawl, 2 squeeze, 3 vault, 4 climb), `IsEnabled`, `IsUnavailable`. Most window vaults read not enabled until the
  glass is broken. The move playing now: the pawn's `Traversal` part, field `CurrentlyPlayingTraversal`.
- A spot is used with the pad's A (interact), and only when James stands at it AND the view looks at it
  (`RequiredViewDotProduct` 0.5). A teleport by coordinates puts him in a wall or on top of the obstacle (the spot's
  root sits 70 cm behind its plane, and below the ground): walk him there. `SetControlRotation` through the connector
  is accepted and changes nothing while the game is paused.
- From the town start save (the autosave `EastCity_Start_A`), walking south: a short street cutscene fires at about
  (-2799, 40156) after some 45 s; a scripted look-turn (`WoodenDoorLFEvent_BP_C_1`) comes about 25 s later; the
  garage-door crawl is at about (-7305, 31050), a squeeze right behind it (from -7906 to -8081 along X, Y 30860); a
  fence vault at (-9349, 41485). LOAD GAME: main menu, Down twice, Enter; the rows are the newest first.
- The view part's `LookOperationLoc` (and its four siblings) returns an object. Skipping the call from a function
  hook froze the game within 0.3 s. Let it run; `ResetLookOperation(Object)` cancels it, and answers yes only when
  asked as the object that started the turn, which is the outer of the handle in the view part's
  `LookOperation.OperationEvents`.
- James's skeleton (388 bones) has `eye_l`, `eye_r`, `head_bn`, `cam`, `parent_cam`.
- The console's `quit` under the real headset ends in a Windows crash reporter box (the run is reported as a crash);
  the game's own menu quit does the same. Harmless so far, but a checker reads it as a crash.
- Under the real headset the flat game window stops answering window messages for 10 s at a time while the game draws
  normally; judge by the plugin's `alive:` line, not the window.
- The connector's pad press: POST `/api/input/gamepad` with `{"buttons": {"a": true}, "duration": 0.3}`. In Git Bash
  an argument that starts with `/Script/` is rewritten into a Windows path: pass the class without the first slash.

## Tool ideas
- 2026-12-10: the hands-off watcher (the mod's `dev-archive/recon/2026-12-09f-first-person/watch.py`) skips samples
  for seconds at a time while a move plays (each look is several connector calls); a per-frame recorder inside the
  plugin (James's place, facing, the camera's place, to a file while a traversal plays) would have told "he pressed
  again" from "the move ran back by itself" at once.


## Learned 2026-12-10 (pretend headset, frame-time tests)

- The prison armory is limited by the processor's RHI thread, not the card: `r.ScreenPercentage` 30 to 87 gives the
  same frame time there. A frame-time test of anything that is card work (light quality, inner size) reads as
  "nothing" at this spot; use it for tests of how MUCH is drawn (shadows, lamps, objects). The town start is the
  opposite: light on the processor, at the simulator's 90 Hz cap below about 100 % inner size.
- James can be killed standing still in the save that sat in slot 0 on 2026-12-10: health 100 to 0 in 23 s during a
  long still measurement; what hit him was not found. That save is NOT the town start (the town start is the save
  where James looks at the big map; this one is further on). The mod's log line `watch: health N (was M)` is the quickest check.
- Closing by the window's own close ends the run cleanly for the saves, but the live checker books it as a crash.

## Tool ideas (2026-12-10)
- State-o-matiC: a "died" verdict (a taught death screen; a health line in the game's log). It said "menu or
  loading screen" ten seconds after James died.
- A measuring batch (cheap.py, aba.py) should stop by itself when `watch: health` drops during it.
- Slot numbers do not stay put: the slots move as the game is played on, so "slots 0 and 1 the town start" (2026-11-22)
  no longer holds. Start runs from our own NAMED saves: `saveswap.py list`, `saveswap.py start <name>`,
  `saveswap.py keep <slot> <name> "<what>"` (the project's dev-archive/tools). Kept so far: the prison armory with
  every weapon; the spot further on from the town start where a still James is killed.
- For any measurement longer than a minute, watch the mod's `watch: health` log line (the project's measure.py stops
  by itself when it drops).

## 2026-12-11: paused without knowing, again; what now says so

- The "controller disconnected" box came up 12+ times in one evening on the pretend headset (8 times in 5 minutes once)
  and pauses the game each time. Enter at the box hides it but leaves the PAUSE MENU up: the game stays paused, at the
  simulator's flat 90 pictures a second, and every timing reads 11.1 ms. Order that works, as before: Enter only
  while the box is up, then `ReturnToGame()` on `InGameMenuWidget_BP_C`, then `SetGamePaused(pawn, false)`.
- The mod (build 86 on) writes `paused yes` / `paused no` on its 5-second `alive:` line; `player.json` here names it,
  and State-o-matiC answers **paused** from it (`state_o_matic.py watch "Silent Hill 2" --game silent-hill-2`). Ask it
  before every reading and after every stretch.
- The game's window title is `Silent Hill 2  ` (mixed case); a terminal's title can hold the same words: find the
  window by the game's process, not by its title.
- Changing `r.ScreenPercentage` while the game runs (58 -> 40) throws green speckles and purple flashes into the flat
  window for about half a second. Harmless; do not do it while someone watches.
- The pretend headset keeps its own flash incidents (`get_flicker_status`; frames per incident under its
  `flicker_incidents` folder): look there before building a capture.
- A fast picture series of the flat window without taking focus: `PrintWindow` with the full-content flag gave 10
  different pictures a second at 1920x1080 (wincap.py in the game repo's recon folder of 2026-12-10i).
- The start crash inside UEVR (exe+0x2ae8984, about 50 s after the pawn) came twice running, both times while Enter
  was being pressed for 50 s because the load-screen line never came; two starts without that were clean. Unproven link.
- Tool ideas: State-o-matiC "pad box up" as its own verdict from a log line too (the mod could write it); a `starts N`
  counter that books this crash by its address.
- 2026-12-11 (later): driving the stick through the connector (`/api/input/gamepad`, 3 s) called the "controller
  disconnected" box up about once per command (17 times in 10 minutes) and James moved 22 cm in all: a walk by the
  connector's pad is not a walk until the box is cured. For the real headset: `launch.py headset` (recon of
  2026-12-09f in the game repo) starts the game and stops at the main menu; three of three starts were clean.
- The mod's own settings file sets the draw distance since 2026-12-11 (`r.ViewDistanceScale 2`, Tefa's word, worn).

## Learned 2026-12-17 (pretend headset)

- In VR the connector moves nothing: its pad (stick and buttons, START too), its keys (`/api/input/key` only taps, whatever `eventType` says) and the pawn's `AddMovementInput` all left James still for 25 minutes. Switch VR Bench on BEFORE the start (`vrbench.py start` with the game's exe path; the project name is not enough), then one right trigger pull through VR Bench passes PRESS ANY BUTTON TO PLAY and VR Bench's left stick walks James. The right stick turns the view and the turn stays.
- The play prompt after Continue fooled a session again: a still camera facing the big map, 1.45 m behind the pawn, and frame times that look normal. Check that James moves before timing anything.
- Object scans through the connector (`objects_by_class`, as the pad-box check does) cause 100-200 ms frames; keep them out of timed stretches.
- Tool ideas: State-o-matiC "still at the play prompt" (the camera does not follow the pawn); a `vrbench.py` stick/trigger command so sessions need no own helper.

## Learned 2026-12-18 (night, pretend headset)

- A script run by the injector cannot `print()` into `log.txt` and `io.open` gives nothing; scripts do not share plain globals (required libraries are shared). A script's way into the mod's log is `uevr.params.functions.dispatch_custom_event("sh2vr_say", text)` (b093 on).
- The bundled `scripts/main.lua` stops loading at its `reticule.registerCustomTargetCallback` call (line 3755; the library has no such function): nothing below it runs, and the log says nothing. Line markers sent as custom events show how far a script loads.
- The connector's `set_position` works across the town: from the town start to a house window 208 m away the level streamed in within 6 s and James stood on the ground (z 106). The house window Tefa vaults: x -9806, y 31141 <-> 31310.
- On the pretend headset James could not be turned: VR Bench's right stick and the simulator's head yaw both left his facing and his walking direction where they were (19 degrees), so a vault that needs him square to the obstacle did not start on Quest A (six tries). VR Bench's left stick walks him.
- The connector's own screenshot tool answers with a long text of the picture: use the simulator's capture instead.
- `r.Lumen.Reflections.Temporal 0` breaks the whole picture at once (pink and white sparkles, black blocks); put back to 1 it is clean within a second. With live switches of the reflections made in the five minutes before, one save load never left its loading screen (once).
- Tool ideas: a `vrbench.py` button command (A, B, sticks) so sessions need no own helper; a way to turn James on the pretend headset.

## Learned 2026-12-18 / 19 (real headset lying still, nobody wearing it)

- The connector's screenshot reads only the flat window, which shows nothing useful in VR. The mod's own `eyeshot`
  (save `sh2vr_eyeshot.txt` in the UEVR profile, read `sh2vr_eyeshot.bmp` beside it) gives both eyes as the game drew
  them, before the upscale and before the menu's own drawing. The game calls DLSS once per eye, each call with its own
  double-wide picture of which only that eye's half is drawn.
- Escape opens the pause menu in VR and `ReturnToGame` on `InGameMenuWidget_BP_C` closes it. `GameplayStatics.SetGamePaused`
  pauses with NO menu on screen (the console's `pause` does nothing). The two are different to the renderer.
- A menu screen up in the first minutes after the game's start (about 170 s after the main menu changes to the DLSS
  size) can show a colour mess in the right eye with the full Lumen reflections on; later it does not. A test that
  needs a clean picture: wait 3 minutes after loading in, or wait 4 minutes at the main menu before loading.
- The player can be placed with the connector's position call; the room of the newest save's start: a metre before
  the gap in the wall is (-8404, 30819).
- The connector's console-variable listing answers 500 when asked for more rows than it has: ask with a smaller limit.
  Its `query=` word filters by name; `filter=`, `search=`, `prefix=` are ignored.
- A crashed game leaves `CrashReportClient.exe` up; the next launch right after closing it failed once (nothing
  started, the log untouched): wait a few seconds, then start again.
- Some console variables are written back by the game every few seconds (and the mod holds some of its own): a switch
  set through the connector may not take. Read it back, or judge by a result that changes both ways.

## Learned 2026-12-19 (evening: cutscenes on the real headset, the puddle on the pretend one)

- A cutscene can be skipped by a HELD Space: key down by PostMessage, the same key down again every 50 ms with the
  repeat bit, key up after 3 s (`cutwatch.py` in the game repo's recon of 2026-12-19k). Taps never skip.
- New Game by posted keys (`newgame.py`, recon 2026-12-04b) works on the real headset too; the opening cutscene ends
  about 220 s after its start.
- The mod's `eyeshot` waits for a double-wide picture over 2000 wide: on the pretend headset it never fires. Use the
  simulator's capture there.
- The pretend headset's head turn moves the game's camera rotation (the camera manager reads yaw and pitch from it):
  a test placed "where the view looks" follows the simulator's head.
- Pictures taken a few seconds apart can differ all over in brightness (the game's exposure); compare a spot by eye
  in crops, or toggle the thing twice, rather than trusting a whole-picture difference.
- The town start: head yaw 215, pitch -22 on the simulator looks at a bright road puddle with the real power lines
  above it.

## Learned 2026-12-19 (late: the last-frame freeze, the pretend headset)

- The town-start street cutscene's trigger is a line of three boxes across the street at y 40890
  (`EastCity_GC20_TiggerCutscene_BP_C` 0/1/2 at x -4068, -2768, -1730), not at (-2799, 40156): James put at
  (-2768, 41500, z 95) by the connector and walked south (pad left stick x -1 with the view at yaw 0) sets it off in
  about 6 s. Placed already past the line, nothing fires. The cutscene moves James 7.3 m on its first cut.
- While the game's world is paused (`SetGamePaused`), the mod's own eye picture (sh2vr_eyeshot) waits on the game's
  tick and only comes after; the OpenXR Simulator's own capture (`screenshot_request.json`, about 0.4 s) works paused.
  At the main menu the eyeshot repeats one frame.
- `east-city-window-vault` save: an enemy reaches James within about 12 s of the load (killed him, n=1): move him at once.
- The restroom behind the main menu: its lamp changes strength in bursts, so a still-head flicker measure there swings
  from 0.4 to 1.2 with nothing changed; it cannot rank lighting settings.
- 2026-12-20 (Tefa): this game's unattended tests need the REAL headset on the desk (he keeps it connected); the pretend headset passed b123's cutscene freeze while the real one showed the view jumping 1.45 m back.
- 2026-12-20 (pretend headset): on `town-start-big-map` after placing James at (-2768, 41500), the pad's LEFT stick (x -1) walks him south (-y) into the street cutscene trigger; forward (y +1) walks east. Writing the controller's ControlRotation did not change that.
- 2026-12-20: the game's own HUD fade panel (`GameplayFade_WidgetBP_C`, child of `GameplayHud_Widget_C`) is a full-screen dark sheet; in VR it shows as a floating dim box on UEVR's menu plane after cutscenes. The mod keeps it collapsed (b125).
- 2026-12-20: Continue after the start screens took 4 Enters 8 s apart, then the main menu (CONTINUE highlighted), then 3 more Enters; check with a simulator picture before pressing on.

## Learned 2026-12-20 (evening, pretend headset with VR Bench, b127)

- Doors: each leaf has its own movement part (`SHDoorMovementComponent`, base `SHDoorMovementBaseComponent`), and the part
  names its leaf (`ManagedDoorMesh`, a StaticMeshComponent; double doors `LeftDoor`/`RightDoor` with `LeftDoorMovement`/
  `RightDoorMovement`). The leaf's `GetLocalBounds` answers (a 96 x 12 x 228 cm box, the origin at the hinge).
  `GetCurrentDoorAngle` reads 0 closed, about 90 fully open.
- `AddPhysicForce(MoveForce)` on the movement part swings the leaf, but only from about 6 a call: 2 and 5 moved nothing,
  6 x 20 calls swung a closed leaf to 57 degrees, 10 x 30 to 88 in 0.2 s; negative closes it (it stopped at about 10
  degrees). n=1 each.
- A door to test on, `town-start-big-map`: the flower shop's double door, leaves at x 3654-3846, y about 49620 (z 17).
  James set to (3700, 49580, 107) stands 40 cm south of the right leaf.
- VR Bench hands with James's turn at 0: the tracking space's forward (-z) is world +x, its right (+x) is world +y, 1 m =
  100 units; the right controller sat 15 cm right of James and 30 cm up from his location with the hand at (0.15, 1.3, -0.2).
- The mod (b126 on) writes `camshake:` lines: the game's shake part reads on before and off after, in the menu and in play.

## Learned 2026-12-20 (late, pretend and real headset, b128-b130)

- With VR Bench's input on, the connector's pad stick does NOT move James (VR Bench holds the sticks at 0): walk with
  VR Bench's LEFT thumbstick instead (forward = east, x -1 = south at James's turn 0).
- The first-encounter save (`first-encounter-autosave-a`): the Lying Figure starts about 4.6 m from James and kills him
  while he stands still. Before any unattended work there: freeze the enemy (`SetActorTickEnabled` false) and move it
  away; the death screen reads "YOU DIED", Enter reloads the autosave.
- The flower shop's right door leaf swings back shut by itself within a few seconds of being pushed open; the left
  leaf stays open. No link between the two leaves.
- The real headset lying on the desk with nobody wearing it goes to sleep: the mod says `headset off` and the game
  draws one flat picture. Frame times then mean nothing for VR.
- After the console `quit`, the game's processes take more than 15 s to go: wait until the process list is empty
  before touching saves.
- The pretend headset's street sits at the 90 Hz cap (11.1 ms) even with the fuller drawing: no frame-time gain can
  show there.
- Render-graph switches set through the connector's cvar call hold (read back after 6 s): `r.RDG.ParallelExecute.PassMin`,
  `PassMax`, `r.RHICmdMinDrawsPerParallelCmdList`.

## Tool ideas (2026-12-20, Gold Digger)

- DONE 2026-12-21: `launch.py` now stops with exit 3 and "HEADSET NOT AVAILABLE" (a real-headset start with the headset asleep ran flat again that day).
- `launch.py` (recon 2026-12-09f): after the start, look in the mod log for `Could not create openxr system:
  XR_ERROR_FORM_FACTOR_UNAVAILABLE` and stop with "the headset is not available (asleep or not streaming): wake it or
  start with `sim`". On 2026-12-20 a real-headset start ran flat for 6 minutes before it was noticed.
- The game's own crash reports (`%LOCALAPPDATA%/SilentHill2/Saved/Crashes/UECC-*`) hold a minidump each:
  `gd.py fold <folder>/UEMinidump.dmp` gives the crash place (exe + offset) in one line. Now on the crashes shelf
  (their CrashContext.runtime-xml).

## Learned 2026-12-22 (real headset on the desk, pretend headset)
- A good test spot for reflections on the real headset: James at (3565, 49461, 110) by the flower shop: power lines overhead, a mirror-like puddle two metres ahead, wet pavement and the wet road in one picture.
- The flower shop's double door: James at (3700, 49580, 107); from there the desk-bound view looks along the shop front, the door at the right edge.
- The mod's eye-picture tool needs a picture at least 1,500 wide: on the pretend headset (1,672 wide at 58 %) it works from build b146 on; its picture is half size (both eyes 836 x 460 there, 1228 x 670 on the real headset).
- The pretend headset's head is turned by its head_pose_command.json (yaw in radians, + = left); yaw 215 degrees, pitch -22 at the town start looks at the road and its puddles.
- Closing the game by its window leaves "a crash on the way out" in the live checker every time (as noted 2026-12-11); no crash folder is written in the game's own crash place.

## Learned 2026-12-22b (real headset on the desk, builds b152 to b155)
- The headset on the desk can be aimed from a script: `sh2vr_turn.txt` in the profile with a number of degrees (+ = right) holds the VR view turned while the file is there (build b152 on); `dev-archive/tools/lookat.py YAW --jpg FILE` turns and takes both eyes' picture, `lookat.py off` ends it.
- With the view turned, James's body stays facing the old way and his jacket hangs in the picture: `SetActorHiddenInGame` true on the pawn through the connector hides it (`recon/2026-12-22b-aim-and-glass/hide.py 1`, `0` to show).
- From James at (3565, 49461): turn +90 looks straight at the flower shop's panes with the posters; turn -90 at the road; no turn at the mirror-like puddle two metres ahead with wires overhead.
- With the view turned at the panes the frame time sits at the headset's cap (13.90 ms): useless for cost tests. Unturned at the same spot it is about 15.2 ms; the town start about 14.3 ms.
- State-o-matiC answers "frozen: the window does not answer Windows" for this game on the real headset while it runs fine: use the mod's heartbeat line (`alive: ... pawn yes`) instead.
- The console `quit` through the connector closed the game in under 90 s four times today; a crash reporter window can stay behind and must be closed before the next start.
- Tool idea: State-o-matiC should not call a VR game frozen when only its flat window is not answering (a fresh log line or a moving frame counter says it lives).

## Learned 2026-12-22c (pretend headset with VR Bench: hands, cuffs, reloads by the robot)

- The robot's hands can be played from a steps file (glides, rolls, buttons): the mod repo's `dev-archive/tools/sim/robot.py`;
  ready files for each gun's reload are in `dev-archive/recon/2026-12-22c-hands-and-reloads/`.
- Weapon spots for the robot (room metres, head at 0, 1.7, 0): right hip (0.20, 1.35, -0.10) pistol, right shoulder
  (0.15, 1.60, 0.10) shotgun, left shoulder (-0.15, 1.60, 0.10) rifle; the left hand's ammo spot (-0.20, 1.35, -0.10).
  Hand into the spot first, the grip 0.5 s later.
- A holster draw is sometimes refused by the game ("input mode 14" in the mod's log), several times in a row, then
  fine again: try again a few seconds later; do not read one refusal as a broken holster.
- The mod's eye picture on the simulator: only the RIGHT half is a real eye view (the left half reads as coloured
  blocks); the right hand with a long gun sits low and right of that view, the left hand is the one to photograph.
- The game's camera manager is not the headset: its place read 167 cm from the shoulders. A bare component with the
  injector's motion-controller state set to hand 2 follows the headset.
- On the simulator James's shoulders sat 80 cm below the headset and 90 degrees off its facing (the arm copy rides
  the capsule). Robot hand poses at face height therefore bend the wrists past 110 degrees: judge sleeves and cuffs
  with the mod's `headanchor` key on.
- The pack's Lua `print` lines do not reach the injector's log.txt: a Lua module's state can only be read through
  what it sends to the plugin.
- The pack's pump counted only with the real left controller within 6 cm of the shotgun's pump bone
  (`shotgun_pump_grab_dist`); since b162 the mod's two-handed hold counts instead.

## Tool ideas (2026-12-22c)

- VR Bench: a ready "reload round" command per game (draw, empty, reload, fire) built from steps files like robot.py's.
- eyeshot on the simulator: say plainly that the left half is not a view, or crop to the right eye.

## Learned 2026-12-22d (pretend headset: photographing what the hand holds)

- From the pretend head the gun in James's hand is a sliver at the bottom of the view however high the robot's hand
  goes (his arms ride the body, about 80 cm under the head), and looking down shows the jacket.
- What works: the robot's right hand at R=0.10,1.62,-0.42 and the simulator's HEAD moved beside it: x -0.12, y 1.66,
  z -0.47 m, yaw -90 degrees (looking right), pitch 0: the gun fills the middle of the right eye from its left side.
- Put the head back to 0 / 1.7 / 0, yaw 0 before any holster, pouch or reload step: those spots are measured from the head.
- The street save with the first Lying Figure: slowing the enemies (time dilation 0.03) the moment the level is up kept
  James unhurt for a three-minute run.

## Learned 2026-12-23 (real headset on the desk, then the pretend headset: guns in the hand)

- Real headset on the desk, controllers asleep: the right hand sits at the tracking origin, about 1.5 m ahead of and a
  little above the eye; a held gun is seen muzzle-first. Good for "is it there" (two pictures, drawn and put away,
  and count the pixels that differ), not for how it looks.
- A long gun (60 cm) from its left side on the pretend headset: the robot's hand at R=0.10,1.62,-0.42, the simulator's
  head at x -0.45, y 1.66, z -0.62 m, yaw -90. Head back to 0 / 1.7 / 0, yaw 0 before any holster step.
- The right shoulder spot for the robot: R=0.15,1.60,0.10. A grip held 0.9 s there is a long press.
- Every console `quit` ends the game with exit code 0xC0000409 (11 of the last 12 runs): the run counts as closed.
- The left shoulder spot for the robot: R=-0.15,1.60,0.10 (the RIGHT hand reaches across). A real-headset start with the
  headset asleep runs flat and the start script says so (HEADSET NOT AVAILABLE): close the game, use the pretend one.
- The robot's left hand on a lever under a long gun held at R=0.15,1.30,-0.20: L=0.15,1.26,-0.27, then y 1.15 and back.

## Learned 2026-12-23, afternoon (pretend headset, a whole run of the guns)

- The game's combat state is readable through the connector (`GetCombatInputMode` on the pawn's `Combat` part): 0 = free. 14 = reloading:
  every holster draw is refused while it stays. Look at it first when a draw "does not work".
- A trigger pull with empty hands makes James take his melee weapon (the iron pipe): the game's own way, not a fault.
- The gun's side for a picture: the right hand across the view, R=0.14,1.56,-0.42 turned 90 degrees, 45 cm in front of the eyes.
- The inventory opens and closes with the pad's Y; a menu needs about 1.4 s before the next button counts.
- The engine keeps the number of rounds of each gun apart: a run that shoots spends them, so copy the state file first.
- Tool ideas: one step player for all games (a text file of hand places and buttons, with a photo at a named step); a watcher
  that writes a line at each change of the combat state, the animation and the weapon in hand (both exist for this game).

## 2026-12-24: the real headset awake on the desk, robot hands (no simulator)

- Works like the pretend headset, with one difference: the room's zero point is at the headset itself, not on the floor 1.7 m below
  it, so hand places written for the simulator must be shifted by where the real headset is (the VR injector's connector tells: its
  head pose). The headset turned out 0.5 degrees off and within 1 mm of zero after the game started.
- Frame times there (Balanced upscaling, card at 96 %): 14.5 ms at the town's start, 16.5 ms in the puddle street by the flower shop, 15
  to 17 ms in the prison armory.
- The connector's call recorder changes how the game behaves (a fault that came at every try stopped with it on): read values instead.
- `quit` through the connector closes the game in about 12 s; Windows then notes a crash of the closed game, harmless, every time.

## Learned 2026-12-25 (real and simulated headset, two unattended nights' worth of runs)

- The game runs on behind other windows once its idle throttling is switched off, and keys posted to its window work there; the
  connector's own key press pulls the game to the front, posting does not.
- The inventory closes with Escape or the pad's B. "Use" at the prison gun room's start opens the save menu; the save menu takes the
  weapon out of the hand first, and afterwards gives one back only while an enemy is near.
- James's start there is about (-54356, 40897, -18145); an automatic save made later in the room loads him by the barred window.
- Killing James for a test: `ReceiveDamage` on his combat component with a damage class. A deadly blow leaves him 1 health, the second kills.
  "You died" waits for any button; about 10 s later he stands in the last automatic save. `ApplyDamage` of the engine does nothing.
- Running: a press of the sprint button while walking (option "toggle"); standing still ends it. `IsSprinting` on the movement component tells.
- The simulator's capture shows the flat menu panel laid over both eye pictures together, so a flat text seems to sit in one eye only.

- In VR the left controller's menu button: a tap opens the inventory (a second tap does not close it, X does), held 0.6 s it opens the pause menu.
- The gun room's save point works only from the start spot, facing yaw 0: after an automatic save James loads elsewhere, so put him back on
  the spot first or "use" does nothing there.
- After a console quit the game needs some 7 s to be gone: put saves back only then.

## Tool ideas (2026-12-25)
- A "long session" helper for any game: a steps file played round after round with one line a round (memory, frame time, crashes).

## Learned 2026-12-26 (pretend headset: steering James, a first-visit run)

- The pretend head steers James: the left stick forward walks him where the head looks. Head yaw 0 degrees = the game's +X,
  90 = -Y, 180 = -X, -90 = +Y (town start: 5.2 m in 4 s of walking each way). So a heading towards a place is
  atan2(-dy, dx); the mod repo's recon 2026-12-26 has scout.py (finds a way, writes it down) and follow.py (runs it again).
- From the town start the road south (-Y) is closed after 39 m by a guard rail over a canal; the way on is east: from about
  (3900, 43350) the road runs some 130 m on and downhill to about (12970, 33690, -223). Calm, nothing hurt James in 2 minutes.
- Standing or running the first 40 m at the town start there is next to no stutter on the pretend headset (13 frames of
  16 ms or more in 2,900): too short and too light to test loading stutter.
- The stutter recorder (sh2vr_hitchlog.txt, a number in it = the long frame in ms) counted 0 graphics programs made in
  10 minutes of standing and running at the town start: programs are not what the long frames there are made of.
- The game's very beginning has its own named save now, `very-beginning-car-park` (James just outside the restroom at the lookout car
  park): made with the game's own function `MakeFullSave(SlotIndex, Title, GrabScreenShot, AllowAsyncOperation)` on
  `Default__GameBaseStatics` (WorldContextObject = the pawn); the save loads James where he stood. `CreateAutoSave` and `SaveGame` are there too.
  The mod repo's `saveswap.py keep <slot> <name> "<what>" live` keeps a save the run itself made.
- The lookout car park: from the restroom door (55927, 48400, 3210) west to a fence at (51180, 50537), then the long road east along
  y 50536 to x 60400: 159 m, calm, nothing hurts James. Heavier than the town start (12 to 14 ms a frame standing, pretend headset).
- New Game: when the button at PRESS ANY BUTTON TO PLAY comes late (the cutscene's first cut 8.5 s after the load screen) the game crashed
  2 of 2 on the mod's b199; under 2 s after, clean 5 of 5. Until cured, press quickly, and say which timing a test used.
- After a crash, stop every start script of that run before the next start: a New Game script still pressing Enter chose CONTINUE in the
  next start of the game (cured in newgame.py: it stops when the game is gone).
- The mod's stutter recorder writes 600 long-frame lines a run at most; a load uses them all. Put its switch file in only once in play, or
  read its 30-second summary lines.
- Lowering the engine's streaming time limits (`s.AsyncLoadingTimeLimit`, `s.LevelStreamingActorsUpdateTimeLimit` 2.5 -> 1.5, registration
  granularity 8 -> 1) made the car park clearly slower (42 % of frames over 14 ms instead of 8 %): do not use.

## Tool ideas (2026-12-26)
- scout.py / follow.py (the mod repo's recon 2026-12-26) belong in Move-o-matiC: "find a way and write it down", "run that way again", for any VR game on the pretend headset.
- The live checker's "window does not answer / answers again" note comes every few seconds on this game under the pretend headset: it should say it once.
- obs-rec: a `start` while the automatic working video runs is refused, and a `stop` then ends the working video instead; and the first `start` after that failed at full size (OBS: "Starting the output failed") until `done` and a second `start`.

## Learned 2026-12-26 (real headset on the desk, the car-park path)

- Walking James with the real headset lying on the desk and the game window kept BEHIND other windows: the connector's pad does nothing
  (10 minutes of stick pushes, he never moved; the pad reaches the game only while its window is in front). VR Bench's robot stick works
  there (`vrbench.py start <exe>` before the game, the real headset, no simulator).
- The view cannot be turned there, so steer by the ANGLE OF THE STICK: a straight push walks along the view's own direction (wherever the
  headset happens to lie: world heading -131 degrees that day), stick right = +90 degrees from it. `follow_real.py` (game repo, recon
  2026-12-26-oblivion-parts) learns the direction with a one-second push and follows a recorded path.
- The lookout car park has a railing along y = 48359 near x = 54354: a path that drifts 40 cm south of y = 48400 gets James stuck in its corner.

## Learned 2026-12-26 afternoon (real headset, frame time by place)

- On the real headset the graphics card is the limit outdoors, no processor thread: lookout car park 15.2 to 16 ms, town start 14.3,
  Martin street 14.2, the room after the garage 13.9 (the headset's pace). Timing a setting indoors shows nothing: use the car park.
- A timing that reads exactly 13.90 has hit the headset's pace: the saving may be larger than it shows.
- Two settings that make the game slower or stutter when flipped live: `r.LumenScene.Radiosity 0` and
  `r.Lumen.ScreenProbeGather.IntegrationTileClassification 0`.

## Learned 2026-12-27 (pretend headset at the real headset's pixel count, full-size pictures)

- The pretend headset draws near the real headset's size with `OpenXR_ResolutionScale=1.420000` in the VR injector's config.txt, written with the game closed (2044 x 2249 an eye; 1.46 is refused: both eyes side by side may be 4096 across). Put 1.000000 back afterwards. The car park then reads 14 to 15 ms a frame, like the real headset.
- The simulator's own capture only photographs its preview window, and with Windows' display scaling on it shrinks that window (1769 x 728) and sets `zoom_scale` back to 1.0 at every start, whatever settings.json said: single dots cannot be judged there. Use the mod's own picture tool instead: `1.0 out` in sh2vr_eyeshot.txt (build b202 on) saves the finished left-eye picture at full size; the mod repo's recon/2026-12-26c-breakdown/outshot.py does it, with `--pitch` and `--move` (the head swinging, the picture taken as it passes the middle).
- The frame time's base wanders between about 14.0 and 15.2 ms at the car park within one run for no known reason: compare only A/B/A readings taken close together.
- Tool ideas: a State-o-matiC or VR Bench "full-size eye picture" that works for any UEVR game the same way (the picture handed back by the upscaler); the simulator's zoom and window size should survive a start.
- The game's own menu settings can be read and set without the menu: the mod repo's dev-archive/tools/profile_set.py (PlayerProfile.sav, each `Adv_...` name followed by a whole number; game closed). saveswap swaps the profile too, so set them after `saveswap start` (`PROFILE_SET="Adv_X=N" startsim.sh`).
- "Sharpen High" in the game's menu is `r.Tonemapper.Sharpen 2` (Medium-era dumps read 0.25); it can be switched live as a console variable and costs nothing.
- Two starts in a row ran at 19 to 21 ms a frame with the card only 78 % busy (2026-12-27 11:05 to 11:15): something else on the PC; check the frame against the card load before trusting a timing run.
- CORRECTION 2026-12-27 12:20: the game takes its menu levels from GameUserSettings.ini (the GFXSettings line), not from PlayerProfile.sav; the profile is written FROM the ini at a start. profile_set.py changes both since then. Check a menu change took by comparing console variables (cvardiff.py), not by the file.
- Outside tools on the pretend headset (2026-12-27): OFXR-Bridge's tray app writes its live numbers to its status.json in the local app data (drawn and shown frames a second, delay): read that instead of a picture. Cheeky Foveated DLSS is off until its data/cheeky.txt says `disableMod=0`; its OpenXR layer installs PC-wide and its uninstaller needs a Yes click.

## Learned 2026-12-28 and 29 (real headset, the whole road and town)

- A start counts as up only after 150 s: ten crashes in the level-streaming code all came 136 to 141 s after the program's start, wherever James stood.
- After a load the main menu's Continue takes about 80 s to play; `alive:` with `pawn yes` in the mod's log is play, the menu says `pawn none`.
- The town's outer parts load only after the big-map cutscene; asked by name (`Class /Script/Engine.Level`) they answer "loaded" but not "visible" before it.
- A jump by coordinates of more than 100 m can freeze the game for some seconds; walk or jump in steps.
- The garage on the road to town: James at (21022, 30818, -339), a station wagon and a narrow window; named save `road-sawmill-gate` starts just past it.
- The kitchen with the cupboard glass: (-8122, 29859), view yaw -81. The flower shop's corner pane: (3910, 50083), yaw -38.
- The picture size (`r.ScreenPercentage`) falls back to 58 at a load until the settings file is written again.
- The mod's own eye pictures (`eyeshot`) can probably be SEEN in the headset as a faint flashing when taken in bursts: none while a person judges light.
- Building the mod while the game runs slows the game to about 30 pictures a second, even at low priority: not while a person plays.
- Tools in the mod repo, recon folders of 2026-12-28: `startreal.sh` (real headset, named save), `roadwalk.py`, `glasstest.py` (sets of settings, picture against picture),
  `flashwatch.py` (only looks: a series now and after every change of the quality rows).
- Tool idea: a "hands off" switch that all of a session's tools obey while a person is playing (no pictures, no builds, no settings).

## Learned 2026-12-29 (pretend headset: making an enemy, the room after the first enemy)

- NO god mode through the connector: `SHDebug_Character_Health_GodMode`, `..._CantTouchThis` and `..._NotEverybodyHurts` on the health part did nothing that could be shown, and a woken mannequin killed James in 18 s with "god" toggled. `ReceiveDamage` on the health part with no damage object does not hurt him either, so it proves nothing as a test. What works for an unattended look: write the health part's `HealthValue` back to 100 a few times a second (the mod repo's recon 2026-12-29c `guard.py`), proven by lowering it by hand first.
- A woken mannequin (its controller's `EnableBehaviorTree`) with James within a few metres taunts, screams and attacks by itself, 20 to 25 a hit; out of reach it walks back to its spawner. Asleep (`DisableBehaviorTree`) it stands dead still.
- The connector cannot hand a CLASS to the game: a function with a class parameter (`BeginDeferredActorSpawnFromClass`) and a write to a class field are both refused ("Unsupported property type: ClassProperty"); soft class references too. Its memory write (POST `explorer/memory`, address + hex bytes) can write the pointer instead; a class's address comes from `explorer/type`. Its Lua has no struct maker (`StructObject`), only `call_function` / `process_event`.
- Blueprint classes answer `explorer/type` only by their whole name: `BlueprintGeneratedClass /Game/.../X.X_C`. In Git Bash a `/Game/...` argument is turned into a Windows path: set `MSYS2_ARG_CONV_EXCL="*"` first.
- The connector's `screenshot` hands back the picture as text; save it to a file and look at the file (recon 2026-12-29c `mq.shot`, `look.py` turns the pretend head and saves one picture per direction, `sheet.py` puts them on one sheet, `rays.py` maps a room's heights and walls with rays).
- The room after the first enemy (med box on the desk): desk top at z 90 around -10055 30700, floor 14, the squeeze gap at -9968 30330; James put at -9990 30520 111 stands inside it. `first-encounter-autosave-a` starts 9 m east of it; a jump there by coordinates is fine.
- After James dies: any button at "You died" (a posted Enter), about 10 s later he stands at the autosave again and everything made by hand is gone.
- Tool ideas: a "keep him alive" switch in the mod itself for unattended runs (health held, one log line per hit), so no outside guard is needed; `look.py` / `rays.py` / `sheet.py` belong in the toolkit for every UEVR game on the pretend headset.

## Learned 2026-12-29 (afternoon, pretend headset: waking, taking, shooting, saving)

- A load test in 8 seconds: `SHGameInstance.ReloadGame` saves the state and comes back from it. From one save to another in 23 seconds: `BackToMainMenu`, swap the slot files, `ContinueGame`. Some faults show only at a fresh start of the program (about 100 s), so end with one.
- After a death the screen says "YOU DIED, press any button to play": A goes on.
- The pretend headset's buttons reach the game only with VR Bench switched on BEFORE the start.
- A loose item: A takes it, X leaves the close-up; in a fight there is no close-up, one A takes the thing at once.
- The game's camera manager is not the head (it stands about 1 m behind James and does not turn with the head).
- `GetItemCount` / `CollectItem` take `ItemDataRowName` (`Pistol`, `HandgunAmmo`, `Syringe`).
- The mannequin hurt by the dev command dies standing; shot with bullets it falls.
- After a crash the game's crash reporter window stays open and can hold the mod's file: close it before installing.
- Once the game froze at the splash while UEVR hooked in (120 s, then its own error); the next start went through.
- The robot's step files are written for the head looking straight ahead: set the head to 0 first, or the hand finds the back instead of the hip.
- `BeginDeferredActorSpawnFromClass`, then `bSaveGame` off, then `FinishSpawningActor`: the thing never goes into a save.

## Learned 2026-12-30

- From mod build b217 on the picture size (`r.ScreenPercentage`) is held at the value in `sh2vr_devcvars.txt`: a test that changes it writes it in that FILE (the last line of a name counts); set through the connector or the console it is put back within a second.
- Walking or looking round by script on the real headset: `sh2vr_turn.txt` "<yaw> 0 <degrees to each side> <degrees a second>" turns the view steadily (b218 on); the controllers asleep, James's sleeves
  hang in the view between a turn of about 120 and 270 degrees: look the other way.
- The finished left-eye picture is the first 2112 columns of the snapshot "out", whatever the picture size; what lies right of it is not an eye.
- The flashlight in the prison save is ON after a load; F switches it off. The town saves have none.
- `menuload.py` (another named save without a restart, about 25 s) works on the real headset too.
- The crash some time after a start comes at the first turn of a 61.6 s clock after James is in play (counted from the injector log's first line).
- Places with a small bright opening in a dark room, good for looking at the bounced light: James at (-8066 30840 105) turn 10 (garage gap), (-9168 30989 102) turn 114 (boarded window with blinds); both near the save `room-after-garage`.
- With the controllers asleep James's sleeve hangs in the view: hide his figure (SetActorHiddenInGame on the player) for a picture test.
- A setting taken out of a settings file keeps its last value in the running game: write the old value first, then take the line out.

## Learned 2026-12-31 (pretend headset)
- Taking a thing the game offers, with VR Bench switched off: the simulator's own controller A does nothing in play; the connector's `POST /api/input/key {"key":"e","eventType":"tap"}` takes it (1 of 1). Its gamepad call wants `{"buttons":{"a":true},"duration":0.3}`; a list of names is accepted and presses nothing.
- VR Bench's A does take a thing and opens a drawer, the way a player's does (5 of 5 on 2026-12-31): switch it on with `vrbench.py start <the game's exe>` BEFORE the game starts, `vrbench.py stop` after.
- The first health drink of a game opens the game's look at it (Zoom, Rotate, Back). It is in the bag only after Back (Quest X, `press.py x`).

## Learned 2027-01-01 (pretend headset: walking by the head, a vault by script, sounds by montage)
- From mod build b241 on, moving the pretend HEAD walks James (the mod's own roomscale walk): head steps of 60 cm, one a second, take him along a street; he stops at walls and kerbs, and the first 25 cm of any head move are a lean that leaves him standing. The head's yaw (radians, + = left) turns the view and him.
- A vault by script: the house window vault of EastCity_13 (its spot at -9879 31225): James set at -9806 31080 (street side), walked 60 cm to the sill by the head, the head turned to face the window, then the interact key E POSTED to the game's window (the mod repo's quietkey.py, letters since today): 5 of 5. The connector's own key press started the vault only 1 time of 3.
- James at -9813 31319 is the far side of that window (outdoors, beside the house); -9865 30240 is a dark roofed room near the mannequin room's door.
- Any of James's animations can be played through the connector: PlayAnimMontage on the pawn with the montage's address (search its name, class AnimMontage). Its sound notifies fire as in play, so sound hooks can be tested without a swing.
- The game's animation sounds are blueprint notifies (AnimNotify_AkEvent_C, parent AnimNotify_SHAkEvent) with the sound in the field `Event`; ProcessNotify is called from the blueprint. A hook that skips ProcessNotify kills the game at once (the script machine); emptying `Event` before the call and putting it back after is safe (24 of 24).
- James's melee attack animations play only whooshes, grunts and cloth by notify; no impact sound is a notify.
- Looking a console setting up by name costs about half a millisecond in this game with the VR injector; listing every mesh part of the loaded town costs 4 to 5 ms. Keep the result, never do either every second.

## Tool ideas (2027-01-01)
- vaulttrace.py / the per-frame view recorder belong in the toolkit for every UEVR game: "record every frame's view around a scripted move and name the frames that jump".
- eyepop.py (two-eye pictures before and after a change, against a control) the same: an "A/B of the two eyes over time".
- The live checker should say the game is gone when its log stops and the process has left (the b244 crash was noticed by the log's end, 50 s before its DONE line).

## Learned 2027-01-01b (pretend headset: walls, fences, doors, weapons in hand)
- The mod's two-eye picture tool (eyeshot.py) photographs the game's picture BEFORE a camera fade is laid over it: a black screen reads as a normal picture there. A fade is checked with the pretend headset's own screenshot (the OpenXR Simulator's capture).
- The chain-link fence at the end of the first street (James stops at -9418 37667) stops James but NOT the game's sight line (LineTraceSingle, visibility, drawn triangles): lines pass through chain-link.
- A solid wall to test against: the dark room at -9570 31159 (James put there faces a wall 55 cm ahead, world +X); from -9770 31177 in the same room a desk stops him 2 m before that wall.
- A free, unlocked door near the first street: SingleDoor_Mist_BP_C_0 at -11878 39461 (z 13), its leaf at -11902 39461. James put at -11992 39462 113 stands 90 cm in front of it, facing it.
- On the save by the mannequin room the weapon manager's RequestEquipWeapon answers true for "WoodenPlank" and "Pistol" (positional arguments), but the VR mod takes a weapon away again that was not drawn from a holster: for a weapon in hand, draw it with the robot's hand (VR Bench switched on BEFORE the start).
- The player's health cannot be set through the connector's ready call (no health field found on the pawn): a death for a reload test needs another way.
- The pretend head's command file can be written 20 times a second for a smooth glide (2 cm every 50 ms = 40 cm/s); the simulator removes the file each time it reads it, and renaming another file onto it is refused while it reads: write the file itself and try again.
- With the pretend head at yaw 0 on that save, the room's +x is the world's +Y and the room's forward (-z) is the world's +X.

## Tool ideas (2027-01-01b)
- startsim.sh should take a switch that turns VR Bench on before the start, so the robot's hands and buttons work in the same run (today a second start is needed).
- wallfade.py's walk (calibrate the room's directions with two 60 cm steps, then walk a world direction until James stops) is a general "walk James to the next obstacle" helper: move it into the toolkit.
- A "final picture brightness" reading from the simulator's capture as a script (today only through the MCP screenshot), for fades and blacks.

## Learned 2027-01-01c (pretend headset with the robot's hands: weapons against a door, a load with a gun drawn)
- The free door SingleDoor_Mist_BP_C_0 stands SIDE-ON to the street: its leaf runs along world X (hinge -11902 39461, handles -11997 39461), its faces look along world Y. James at -11992 39462 stands in the leaf's line and blocks it (nothing pushes it from there). Stand at -11950 39391 113 (south) or -11950 39531 113 (north): he faces world +X, so a push is the robot's hand going SIDEWAYS (room +x from the south, -x from the north). The door swings both ways and mostly falls shut again within seconds.
- The start script takes BENCH=1 (the mod repo's recon/2026-12-26c-breakdown/startsim.sh): VR Bench on before the start, the old hand file cleared; quit.sh switches it off.
- The mod repo's tools/sim/draw.py: its plain 0.4 s press is the mod's LONG press (right hip = the revolver, right shoulder = the sawn-off); add the word `short` for the pistol and the shotgun; `right back` draws the melee weapon (the plank on this save). The same call again puts the weapon back.
- A door's angle while the robot pushes: the mod repo's tools/sim/doorangle.py <door actor name> <seconds> (GetCurrentDoorAngle five times a second).
- A load in 8 seconds with a gun in hand works through the connector: ReloadGame on the game instance (search SHGameInstance_BP_C, the object under /Engine/Transient) with bSaveOnDisk false, Title, GrabScreenShot false, Movie null, UnskipableLen 0. After it the arm rig is a new actor and a weapon that was put away is gone from the level until drawn again.
- The connector's type lookup by a short name answers 404; the UEVR MCP's get_type with the whole name (Class /Script/SHProto.X) works.
- The game's melee hit check (AnimNotify_MeleeAttackCheck) is native with no readable fields; a melee weapon's attack table rows hold only slide and camera numbers, no hit shape.

## Tool ideas (2027-01-01c)
- doorangle.py and "stand squarely in front of a leaf" (work the spot out from the leaf's hinge and handle places) belong in the toolkit for any game with physical doors.
- draw.py should read the spots from the mod's settings file instead of its own copy.
- 2027-01-02: The main street west of the town start (James around -10500..-15600, 40300..40420) has three Lying Figures and a Creeper; an unattended walk there took James from 100 to 13 health in 22 minutes, with the enemies slowed to 0.03 and after one call of the god-mode toggle. What was done next (no hit in the six minutes after: one observation, not proof): CustomTimeDilation 0 on every Character that is not the pawn, and the pawn's Health component field HealthValue written back to 100. Do both BEFORE the first run there, and look at the mod's 'watch: health' line after every batch.
- 2027-01-02: The wide road's middle for mist tests: James at -10500 40420 92, the road's axis is world yaw 200 (180 looks into the shop fronts). The doorway under the little roof: James at -8980 31482 107, the view along yaw 172 (the headset on the desk sits lower than a worn one).

## Learned 2027-01-02d (real headset on the desk: the strip fill's proof run)
- The finished picture of the left eye is about 2120 columns wide as the mod's frame burst sees it; a burst takes at most 48 pictures and a width that is a multiple of 4 (a bigger ask: "no burst came", and the log says why).
- `sh2vr_turn.txt` holding `80 0` turns the view from the camera's yaw 120 at the wide-road spot to look along the road (200); stripeshake.py refuses to start while that file is there.
- The wide road, 20 minutes unattended with `mq.py slow 0` (repeat it after every run: figures load as James walks, 3, then 4, then 6 at the doorway) and `guard.py` running: no drop of health.
- The start at `town-start-big-map` on the real headset takes about 95 s to "paused no"; OFXR's status.json shows app_fps and output_fps only once the game is in play.
- Closing by the console `quit` leaves Windows' "crash on the way out" note (0xC0000409) every time: the known harmless one (F-328).

## Tool ideas (2027-01-02d)
- stripeshake.py, stillmist.py and gputime.py should take `--file <name>:<text>` like doorway.py does, so a switch file is put and taken away by the run itself.
- bandlook.py / fadelook.py (the mod repo's recon/2027-01-02-strip-fill): "is a change in the shown picture, and where" and "does it fade or go at once" are general questions; move them into the toolkit.
