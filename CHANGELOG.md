# Changelog

## v2.0.4 — 2026-12-05

### Fixed
- **The game gets your pad as player 1 again with a SCUF or another pad that shows up as a wired Xbox 360 pad.** Windows numbers those pads in the order they connect, and a hidden one keeps its number, so the real pad stayed player 1 and the relay's virtual pad became player 2. A game that only listens to player 1 then got no controller at all. Now, when that pad drops, the relay re-creates its virtual pad so it takes player 1. If your real pad is player 1, the window says **Replug it once so the game gets player 1**: unplug it (or its dongle) after Ready and plug it back in.

## v2.0.3 — 2026-12-05

### Fixed
- **SCUF and other wired-360-style pads really are hidden now.** v2.0.2 looked for the pad's Xbox device one level too close and never found it, so those pads still showed up twice. It now looks up to three levels. Confirmed with a SCUF Envision dongle.

## v2.0.2 — 2026-12-05

### Fixed
- **Pads that show up as a wired Xbox 360 pad are hidden too.** That's a wired 360 pad, or a dongle that pretends to be one, like the SCUF Envision's. The game reads those through the pad's Xbox device, one level above the part the relay used to hide, so the game still saw them. The relay now hides that one as well, and turns it back on when you quit, like before. Confirmed with a SCUF Envision dongle. Needs HidHide switched on for controllers, which v2.0.1 does.

## v2.0.1 — 2026-12-05

### Fixed
- **Your real controller is hidden again on PCs where the relay installed HidHide itself.** HidHide only hides anything once Windows loads it for controllers, and the relay's own HidHide install never set that up. HidHide's official installer does, so PCs that had it before were fine. Elsewhere the relay said Ready while the game saw both pads. On start it now checks and switches it on, once, behind the same admin prompt and System Restore point as a driver install. It refuses unless HidHide's driver is installed and running, and the uninstaller takes it back out.
- **No more false Ready.** After hiding your controller the relay checks that HidHide really sits on it. If not, the window says Not hidden and to replug it or restart Windows.

## v2.0.0 — 2026-11-01

### Changed
- **No mouse, no keys.** The relay no longer sends mouse movement or key presses of any kind. Head tracking and RB free look move two axes on the virtual joystick (Slider0 and Slider1), which you map on the game's own HOTAS screen. [Why we don't think this gets flagged, and what nobody can promise](README.md#no-mouse-no-keys).
- **The mouse felt sharper.** Joystick look is a little less precise, and the game can snap to center near the middle. v1.4.1 stays up if you'd rather have the mouse version and accept the risk.
- `+` and `-` only change head tracking speed now. There's no stick speed setting, because the game reads the axis directly.

### Added
- **A real window.** Live sticks, buttons and head tracking on one tab, with the settings behind the gear. It lives in the taskbar, closes to the tray and follows Windows' light or dark theme. The console is the same code, one click away: gear, then App, then Show console.
- **Mapping tools.** `Ctrl+Alt+K` and `Ctrl+Alt+L`, or buttons on the Look page, push one look axis alone for 8 seconds so the game's bind screen can see it. Menus only: they refuse unless the relay is in HOTAS mode and the mouse cursor is showing.
- **Two head speeds.** Left/right and up/down each get a slider, and they work while you fly.
- **Three head styles:** Position, Circle and Speed (`look_axis_style=`, `Ctrl+Alt+J`), and a center skip for Position (`look_center_skip=`, `Ctrl+Alt+Up` and `Down`). [Which to use](docs/HEAD_TRACKING.md#which-style-to-use).
- **Report a problem.** Copies a report and opens GitHub's issue form with it filled in, in your own browser. You need a free GitHub account. Nothing is sent until you press Submit.
- **Show my camera.** Your picture in the head ring, in this window only, off by default.

### Updater
- **It can carry a major release.** It installs whatever the update zip holds, including new files and folders, instead of three fixed programs. If any step fails, everything goes back the way it was. Your settings are never replaced, and a copy of them is kept as `ruthless_controller_relay.ini.before_update`.
- **A release with no update zip** tells you it needs the full download, instead of just saying the download failed.
- **A fresh temp folder for every try,** and it's removed afterward. A download that stops partway is caught before anything changes.
- **It keeps looking.** If the PC isn't online yet when the relay starts, it tries again a few times, and a relay left running looks again once a day. A note in the tray tells you, for anyone who starts in the tray.
- **Try again** after a failed update, and **What's new** before you install. `--test-update` checks the swap and the way back on real files.

### Removed
- `freelook_speed=`, and the Left Alt hold from free look and head tracking.

### Not there yet
- First run and a pending reboot still use the old console screens, and the tray menu isn't dark.
- The window needs administrator rights like the relay itself, so a second launch shows a UAC prompt before it brings up the first one.

### Updating
- **From 1.x:** you have to [map the look axes](README.md#map-the-look-axes-once) once in your game, or RB won't move the camera. A note in the tray reminds you the first time. Your other settings stay.
- **From a version before v1.4.0 with `U`:** the updater only replaces the programs, so get the [full zip](../../releases/latest) once to keep head tracking.

### Build
- `src/relay_ui.c` is the window, included by `src/hotas_relay.c`. The full build adds `-Wl,--subsystem,windows -luser32 -lgdi32`. The SAFE build has no window and stays a console program. See [Building from source](README.md#building-from-source).

## v1.4.1 — 2026-11-01

### Fixed
- **The relay could listen to the wrong device.** If your controller was off or still waking up when the relay looked for it, the relay could settle on another joystick Windows listed, even a dead one, and never look again. The window said `generic DirectInput`, the `INPUT` box said `HOTAS` and `Updates/sec` stayed at `0.0`. Your sticks did nothing and your real controller stayed visible to the game. Now Xbox-style pads are only ever read through XInput, and the relay won't settle on a device that isn't sending anything. A joystick that only reports when it moves gets picked up the moment you touch it. ([#11](../../issues/11))
- **Closing the relay could hang** if Windows kept refusing to remove the virtual joystick. It now moves on.

### Added
- **`JoystickDoctor.exe`** in the zip. It lists every joystick Windows knows about, shows which ones are really sending data, and offers to remove old leftovers. It never touches keyboards, mice or drivers. `--list` prints a report you can paste into an issue.
- **[FAQ](docs/FAQ.md),** starting with what to do when the sticks do nothing.

## v1.4.0 — 2026-11-01

### Changed
- **Head tracking is built into the relay.** The tracker is now C code inside the relay, ported from opentrack 2026.1.0's NeuralNet tracker and Accela filter, with the same models, image steps and filter settings. There's no separate program, window, tray icon or local network port any more.
- **The camera has one rule:** it's on only while free look is set to head, you're in HOTAS mode and the game you picked is running. Anything else, and it's off.
- **Virtual cameras work,** such as OBS Virtual Camera and NVIDIA Broadcast. They only deliver video while their own apps run.
- **The zip drops from about 47 MB to about 18 MB.** Its `head_tracker` folder holds only Microsoft's ONNX Runtime engine, the head models, and the Visual C++ runtime files the engine needs.
- The HEAD box says WAITING instead of NO TRACKER, and the same on `hs=1` in the guides.

### Removed
- **opentrack.** With it go its window for tuning smoothing and curves, and support for TrackIR-style hardware and other trackers. [v1.3.1](../../releases/tag/v1.3.1) is still there if you need them.

### Updating
- **From v1.3.x with `U`:** the updater only replaces the programs, so get the [full zip](../../releases/latest) once to keep head tracking, then press `H` to pick your camera again. You can delete the old `opentrack` folder. If you installed opentrack with v1.3.0, it isn't needed any more, and you can uninstall it like any other program.

### Build
- Adds `src/head_tracker.c`, which `src/hotas_relay.c` includes, and the ONNX Runtime headers in `third_party/onnxruntime`. No longer links `ws2_32`. See [Building from source](README.md#building-from-source).

## v1.3.1 — 2026-11-01

**Everyone on an older version should update.** If you update from v1.3.0 with `U`, get the [full zip](../../releases/latest) once for head tracking, because the updater only replaces the programs.

### Fixed
- **Hiding the real controller on a fresh PC.** The relay only looked for HidHide's command-line tool in Program Files, where only HidHide's own full installer puts it. On a PC that got HidHide from the relay, the tool wasn't found, so the real controller could stay visible to games. It now uses the copy in the zip's `drivers\hidhide` folder when Program Files has none.
- **The SAFE build** no longer shows the `F`, `H` and `C` keys or the HEAD box, which it doesn't have, and a saved `freelook=head` no longer turns free look off in it.
- **A one-time cursor jump.** If focus moved to another program while you held `RB` in head tracking, letting go could move the desktop cursor once.

### Changed
- **Head tracking needs no install.** The zip now has a trimmed copy of opentrack in an `opentrack` folder instead of its full installer: unmodified files, with only the webcam tracker, the Accela filter and the UDP output. It runs in opentrack's portable mode, so its settings stay in that folder and nothing goes in the registry or your Documents. Delete the folder and it's gone. The zip drops from about 190 MB to about 47 MB.
- **The startup and waiting screens** say whether head tracking is ready.
- **The home page and cheat sheet are rewritten,** with a table of what's different in each version. The zip now includes `LICENSE.txt` and `THIRD_PARTY_LICENSES.md`.

## v1.3.0 — 2026-11-01

### Added
- **[Head tracking](docs/HEAD_TRACKING.md) (optional, off until you turn it on).** Turn your head and the camera follows, using any webcam. Press `H` in the relay window to set it up: it offers to install opentrack, lets you pick your camera and game, and sets everything else up itself. Press `H` again any time to change either. The relay runs opentrack only while free look is set to head.
  - **Anti-cheat notice:** it sends your head movement to the game as software mouse movement, constantly. One player using a head tracker has reported a ban for hacking, and the game studio's CEO said its detection may have seen it as inhuman mouse movement. There's no official rule or outcome yet, so nobody can promise it's safe. Use it at your own risk.
  - It only moves the mouse in HOTAS mode, while the game you picked is focused, your cursor is over it, and the game has hidden the cursor. So your desktop, other programs and in-game menus are left alone.
  - Tap `RB` to recenter. Hold `RB` to pause your head and steer with the stick, and let go to return to where your head has it. `RB` + `R3` freezes the camera.
- **HEAD box in the relay window.** A dot shows where you're pointing, with a word for what it's doing. No extra rows of numbers or windows.
- **`F` key:** switch free look between off, normal and head tracking.
- **Update check.** Once per launch, the relay asks GitHub for the latest version number. If there's a newer one, the title line says so and `U` offers to install it, keeping your settings. It always asks first and tests the new version before swapping it in. Turn the check off with `C` or `update_check=off`. Not in the SAFE build.
- **Single instance.** Opening the relay a second time brings the running one to the front.
- **Discord's noise filter from a Stream Deck (optional, separate from the relay).** A small Vencord plugin in `extras/vencord-bridge/` switches Krisp with no window popping up. [Guide and notice](docs/STREAM_DECK.md#discords-noise-filter-from-a-stream-deck-vencord).
- **Stream Deck and scripts:** `freelook head`, `freelook=head` in the status line, and `hs=`, `hx=`, `hy=` (head status and position) on the `input` reply.

### Changed
- **The zip now includes opentrack's installer**, so everything head tracking needs comes in one download. It's much bigger because of that: about 190 MB, up from 3 MB. Updates through the relay stay small.

### Unchanged
- With head tracking off, the path from your controller to the game is exactly as before. The virtual joystick is the same, so your game bindings keep working.

### Build
- Now also links `oleaut32`, `ws2_32` and `winhttp`. See [Building from source](README.md#building-from-source).

## v1.2.0 — 2026-10-05

### Added
- **Stream Deck and macro-pad control (optional, off by default).** Set `control_pipe=on` in the ini, and a Stream Deck, any macro pad or a script can:
  - switch HOTAS/Normal mode,
  - flip the virtual pad between Xbox and PlayStation,
  - turn free look on or off,
  - read the mode, controller, battery and live input,
  - close the relay cleanly.

  It works while an administrator game has focus, where keyboard shortcuts sent by other apps are blocked. It runs over a local-only pipe that understands just these commands. Commands are applied between controller reads, so input is untouched. The `_SAFE` build leaves it out. Guide: [docs/STREAM_DECK.md](docs/STREAM_DECK.md).
- **`RelayControl.exe`**: sends one of those commands from a Stream Deck button, a shortcut or a script (`RelayControl.exe mode toggle`). No admin prompt, no window.
- **Discord button in Normal mode (optional, off by default).** Discord's keybinds can't see the virtual Xbox pad, so Normal mode had no controller button Discord could bind. With `discord_button=dpad_down`, D-pad down in Normal mode also presses virtual-joystick button 18. Nothing else uses it on an Xbox controller, and typical game joystick bindings don't either. Bind Discord's Toggle Mute to it. HOTAS mode is unchanged. A press only counts if it starts in Normal mode. Details: [docs/STREAM_DECK.md § Discord button](docs/STREAM_DECK.md#discord-button-in-normal-xbox-mode).

### Changed
- Nothing changes unless you turn these on. With `control_pipe` and `discord_button` left at their defaults, the relay behaves exactly like v1.1.0, and the virtual joystick is identical: same 20 buttons, same axes.

## v1.1.0 — 2026-10-02

### Added
- **Free look in HOTAS mode.** Hold RB and the right stick's left/right turns the camera, while up/down keeps flying pitch. Let go and the camera snaps back; the stick flies again instantly.
  - **Lock:** RB + click R3 keeps the camera where it is after you let go. Tap RB or click R3 to unlock.
  - **Speed:** change it live with `+` / `-` on the dashboard. It's saved as `freelook_speed=` in the ini.
  - **Off switch:** works through the game's own Left Alt + mouse free look. Turn it off with `freelook=off` in the ini for games where that isn't free look.
  - Details: [README](README.md#free-look-hotas-mode).
- **A tiny dead zone on the virtual gamepad's sticks (Normal mode only, about 3%).** Some hall-effect sticks wobble a hair off center, and games with no dead-zone setting of their own show that as drift. It's scaled, so the stick still starts smoothly from zero and still reaches full deflection. HOTAS mode is unchanged and still passes the stick through untouched.
- **The dashboard shows a loud banner while you're in free look** (yellow) or have the camera locked (magenta).

### Changed
- **Steadier virtual-joystick output.** Every update now goes to the virtual joystick as one complete report, re-sent at a steady 1,000 per second like a real joystick, even when nothing moves. Before, it only sent anything when the stick moved, and each change arrived as about 25 half-finished pieces. Some games act on each report as it arrives, and those saw stutter while moving and stalls when the stick was held still.
- **The virtual joystick now declares two extra slider axes and 20 buttons.** Existing bindings keep working, because the axis and button numbers that were already there didn't move. Some games remember joystick bindings in odd ways, so it's worth a quick check after updating.

How free look ended up working this way, including the approaches that didn't: [docs/DEVELOPMENT_JOURNEY.md](docs/DEVELOPMENT_JOURNEY.md#free-look-in-hotas-mode-three-dead-ends-and-what-worked-v110).

## v1.0.1 — 2026-10-01

**Bug-fix release. Everyone on v1.0.0 should update.**

### Fixed
- **The relay could lock onto its own virtual controller after your real controller turned off or fell asleep.** The dashboard said READY but showed `Updates/sec: 0.0`, a "wired" battery and frozen stick values. Turning the controller back on did nothing, and the game had to be restarted. Most noticeable with wireless controllers that put themselves to sleep after a few minutes of no input.
- **The game lost its virtual controller whenever the real one disconnected.** The virtual gamepad is now created once and stays for the whole session, as the design always intended. It sits centered while nothing is connected, so the game keeps the same controller across any number of disconnects and reconnects.
- **Your real controller could become visible to the game after it reconnected.** When the relay briefly couldn't find the controller (for example while it was asleep), it removed it from HidHide's hidden list. It now stays hidden.
- **A stick or button held at the moment the controller dropped could stay stuck.** Both the virtual joystick (vJoy) and the virtual gamepad now get one centered, released frame on disconnect.
- **Rumble is forwarded to the reconnected controller even if it comes back on a different slot.** Previously the slot was fixed at startup.

### Added
- The version number now shows at the top of the relay window.

### Build
- Now also links `cfgmgr32` (`-lcfgmgr32`). See [Building from source](README.md#building-from-source).

Full write-up of what was missed, how, and why: [docs/DEVELOPMENT_JOURNEY.md](docs/DEVELOPMENT_JOURNEY.md#a-sleeping-controller-made-the-relay-read-its-own-virtual-pad-fixed-in-v101).

## v1.0.0 — 2026-09-09

Initial public release.
