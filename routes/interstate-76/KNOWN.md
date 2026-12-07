# interstate-76: what we know about driving it

Read before every launch. Add what you learn the same session (`known FOLDER --add ...`).
Only game facts: no paths, machine names or people.

## Install

- 2026-11-29: GOG offline installers 2.1.0.17 (signed by GOG Limited), one for Interstate '76 and one for the standalone Nitro Pack. Both install with no window and no Windows Yes click: `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /NOICONS /DIR="<folder>"` (exit code 0, each in its own folder).
- 2026-11-29: Game programs: Interstate '76 is `i76.exe` (mission editor `BUILDER\I76EDIT.EXE`); the Nitro Pack is `nitro.exe`. Each folder also has `GOGLauncher.exe` and a `Launch ... .lnk`; both ship `glide.dll` / `glide2x.dll` (a Glide wrapper) beside the game. Not launched yet: which program GOG's shortcut actually starts, and with which renderer, is still to be seen.

## Menus

- 2026-12-01: (I26): settings live in %APPDATA%/I26/shell.cfg, which the game reads at start and did not rewrite on a --quit-after exit. Needs [shell] version=13 or older-version defaults are forced back. Graphic Detail bytes are [shell] graphics=PackedByteArray(16 bytes), default 5,1,0,1,1,1,1,2,2,1,1,1,3,2,1,1 (byte 0xd = rear mirror 0 off/1 low/2 high).
- 2026-12-01: (I26): Esc opens the pad, items Abort Mission/Play Options/Graphic Detail/Audio Control/Control Configuration/Mouse Options/Exit; Enter on Abort Mission opens Replay/Abort Mission/Exit Game; Exit Game asks Yes/No (Yes first). Blind in VR one Enter sometimes acted twice (Replay).

## Controls

- 2026-12-01: (I26): --hold-throttle drives forward on its own; I76_NO_SCRIPT_CAM=1 keeps the mission script off the camera; --mute, --skip-movies, --skip-cutscenes work.
- 2026-12-01: (I26 VR, OpenXR Simulator): head yaw is set with the simulator MCP set_head_pose (negative yaw = right). The simulator's own screenshot / validate_stereo timed out this run; Menu-o-matiC look on the window titled Simulator works (both eyes side by side).
- 2026-12-02: (I26 VR, simulator): the seated recentre makes the current head yaw 'forward', so set turns relative to it (from a recentred 53, yaw 106 looked 53 degrees left).
- 2026-12-07: (I26 VR, simulator + VR Bench): the simulator presents Touch controllers (oculus/touch_controller) and I26's action map binds grip, trigger and the grip pose for both hands there. VR Bench plays the hands from %LOCALAPPDATA%/VRBench/input.json (one held state, rewritten per step; quaternion x,y,z,w; -Z is the controller's forward; roll +30 = top to the left). staging/interstate-76/tilt_drive.py drives a tilt-steering test (--move for the run on open road); vrbench start <Godot exe> before the launch, vrbench stop after.
- 2026-12-07: (I26 VR tilt steering, I26-VR c64906a): right grip squeezed + roll 30 degrees = steer 0.318 at the defaults; right trigger throttle, left trigger brake; I76_TILT_LOG=1 logs it every 2 s and I76_INPUT_LOG=<file> logs sent and car steer per tick. Start a steering test after the mission's own start (about 15 s of ticks): the car drives itself forward first.
- 2026-12-07: (I26 VR, simulator): the eye buffer is the simulator's render_width/render_height in its settings.json, read when the session starts; set_headset_profile changes only FOV and IPD. 1680x1760 (the Quest 3 figure) becomes 1344x1408 after I26's 0.8. vr_sim_run.sh does it for one run with I26_SIM_RENDER=1680x1760 and puts it back.
- 2026-12-07: (I26 VR, simulator): I76_FRAME_PROFILE=1 exported before vr_sim_run.sh prints frame-profile lines and a frame-profile-result at quit with the game's own GPU and CPU times, unaffected by pacing; fps-log's frame ms is wall time and includes the simulator's cost. At 1344x1408: GPU 7.3 ms mean, 8.3 ms p95.
- 2026-12-07: (I26 VR, simulator): for a jitter run turn the head only with enable_pose_sweep (0.25 Hz, yaw 30, pitch 15, roll 15), never set_head_pose. The sweep hands a new pose on only about 30% of frames, so BeG0nE always says JITTER with the pose as cause on the simulator; the game is cleared when camera-held matches stale-pose second by second (begone.py ask camera-jitter latest seconds A B).

## Leaving

- 2026-12-02: (I26 VR): WM_CLOSE sent to the window titled 'I26 (DEBUG)' alone logs 'quit: window close request' and exits with code 0 in about a second, VR session running (simulator, n=1).
- 2026-12-07: (I26 VR, build with the quit fix, simulator): WM_CLOSE to 'I26 (DEBUG)' logs 'quit: window close request' then 'exit watchdog: armed at the quit request ...' and exits code 0 in about 5 s (n=1). WM_CLOSE to the simulator's preview now ends the game too: the simulator pushes STOPPING, IDLE, EXITING; the game logs 'vr: session stopping', the 30-a-second hold line, 'vr: instance exiting with no quit asked ... quitting', and exits code 0 in about 1 s (n=1). The hold-only path (STOPPING with no EXITING) cannot be made on the simulator: its focus switch gives only VISIBLE/FOCUSED.

## Hazards

- 2026-12-01: (I26): Godot's --windowed --resolution WxH is ignored (window came up 1920x1082 over the whole screen, project mode is fullscreen). The working fixed window is shell.cfg [port] resolution="1280x720" with no window flags on the command line: measured client 1280x720, windowed. VSync is on by default with no env switch: [port] vsync=false.
- 2026-12-01: (I26) every run logs: boot_splash.png has no loader (fixed 2026-12-02: run `godot --headless --path game --import` once after a fresh clone, as upstream's DEVELOPMENT.md says), Ground102_Color missing (a ground texture fetched by the fork's tools/fetch-ground.sh, a Linux script: not run here yet, so one ground looks plainer than intended), and a handful of leaked Vulkan RIDs at exit (harmless).
- 2026-12-01: (I26 VR): launching through WinGet's godot / godot_console LINK breaks the .NET build: a '.NET assemblies not found' box (it looks for GodotSharp beside the link), then a crash (0xC0000005) once OK is pressed. Launch the real exe in the WinGet Packages folder.
- 2026-12-01: (I26 VR): in VR no 2D layer is drawn (pause menu, end menu, HUD text): neither eye shows it and the desktop window stops updating. Menus can only be driven blind until the panel (VR-DESIGN step d) exists.
- 2026-12-01: (I26 VR): the OpenXR Simulator's preview is a top-level window of the GAME's process and ends the XR session on WM_CLOSE. Close the game only through the window titled 'I26 (DEBUG)', never the process's main window or taskkill without /F.
- 2026-12-02: (I26 VR): Godot switches viewport object picking off while rendering stereo (log warning). Cockpit buttons cannot be mouse-picked in VR; they need a ray from hand or head.
- 2026-12-02: (I26 VR, this PC): the OpenXR Simulator MCP's perf_live_summary needs openxr_sim_frametime.exe, which is not built here; read the frame rate from the simulator window's title instead.
- 2026-12-07: (I26 VR): Windows' IsHungAppWindow reports 'I26 (DEBUG)' hung all through a VR run while it answers WM_NULL in under 10 ms and frames run at 60: the live checker's HUNG FAIL and the Collector's hung=1 are false alarms for this game in VR.
- 2026-12-07: (I26): every VR launch prints two OpenXR-Loader errors ('chained CreateInstance call failed', 'xrCreateInstance failed') before the instance is created fine on the simulator; harmless so far.
- 2026-12-07: mission t01 ends itself ("you have to keep up with Taurus") about 50 s after the start if the player's car does not follow Taurus (`t01js01`, the silver car); a robot must start driving at once. The OpenXR Simulator's window can sit as a thin strip (1728x170): size it after the mission runs, it puts its own size back while the session starts. `[measured]`
- 2026-12-07: (I26 VR, simulator): the simulator's preview costs 6-9 ms per xrEndFrame (detectPaint in its log), so a game with 7 ms of GPU runs at only 49-59 fps on it. fps-log and frame-profile stop while the game is paused (t01's mission-end menu at about 51 s with nobody driving).

## Tool ideas

- 2026-12-01: staging/interstate-76/fp_run.sh (one profiled run on Windows) and fp_verdict.py (CPU or GPU verdict and comparison table from the logs) - candidates for the fork's tools/ once proven.
- 2026-12-01: State-o-matiC said 'still' for a game-owned error box; a 'dialog' verdict (class #32770 owned by the game pid, its text read) is designed in interstate-76 engine-research/2026-12-01-live-use-checker-design.md, with a live checker that proves the Collector, rider, logs and State-o-matiC are engaged during a run.
- 2026-12-07: a live-game MCP for Godot: `godot` (godot-mcp-runtime by Erodenn, MIT, built from source under ~/Tools, Node.js LTS). I26 is launched by hand (simulator settings), so call its run_project with attach: true first, launch, use the runtime tools, then stop_project. While attached it adds an autoload to game/project.godot and `.mcp/` to .gitignore: never commit those. Its live script runs GDScript, not C#. Lanes' engine-mcp.py has no Godot route yet (RE Engine and Unreal only): worth adding.
- 2026-12-07: godot MCP live use on I26 (attach mode): run_project attach:true started in parallel with a 3 s delayed launch works in this .NET project (bridge up, get_ui_elements reads the live HUD and debug label). take_screenshot of a VR run is black (it grabs the XR eye buffer). run_script asks a confirmation prompt that an away /lm cannot answer (times out): register the server with GODOT_MCP_DISABLE_ELICITATION=true for /lm. After the game quits by itself the autoload stays in game/project.godot until stop_project; stop_project removes it but leaves a new game/.gitignore and game/.mcp/ (delete both).
- 2026-12-07: staging/interstate-76/vr_sim_run.sh launches one simulator run and keeps the console (the watchdog's stderr-only line) in %APPDATA%/I26/logs/console-<stamp>-<tag>.txt with the exit code and run time; Gold Digger now shelves those files.
- 2026-12-07: on VR Workshop's yes, the godot MCP is registered with GODOT_MCP_DISABLE_ELICITATION=true (user scope): run_script, render_movie and a spawned run_project no longer wait for a confirmation prompt, so an away /lm can run live GDScript in I26. From the next window on; Claude Code's own tool permissions still apply.
- 2026-12-07: built: staging/interstate-76/follow/ - a sensor planted through the godot MCP's bridge (cars are `CarNode` nodes under /root/Main named after their car file; the player is `vppirna1`, -Z forward) and a driver that steers VR Bench's hand by roll; bridge.py talks to the bridge directly (port and token from game/.mcp/...), fast enough for a 30-a-second loop. The godot MCP still asked to confirm run_script after GODOT_MCP_DISABLE_ELICITATION was set: the server process only reads it at start (`/mcp` reconnect).
- 2026-12-07: BeG0nE's camera-jitter report said 'the recording broke at 49 s of the log: game closed' while the game ran on to 193 s and closed normally: the recorder's game-closed detection misfires on I26 VR (Lanes plugin side).

## What failed

- 2026-12-01: (I26 VR): a window close request quits flat or before the XR session runs (4.9 s), but with the session running it logs 'vr: session stopping', frames go unpaced (~450 fps) and the process never exits (simulator): a forced end is then the only way out. Settled 2026-12-02: that close went to the simulator's preview window; see Leaving. A robustness patch (quit on runtime EXITING, 30 fps hold after STOPPING, a Windows watchdog) waits in staging. Applied 2026-12-07 (I26-VR 4bcf42e), not yet run.
