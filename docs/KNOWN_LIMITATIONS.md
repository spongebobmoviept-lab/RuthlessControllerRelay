# Known limitations

These are real, deliberately investigated conclusions, not gaps left from lack of effort. Each is written up in enough technical detail here that nobody needs to re-derive it from scratch.

## Steam Input must be disabled

If you launch your game through Steam, two separate Steam settings can each independently break this software, and both are worth checking:

- **Steam Input** — Steam's own controller-remapping layer, active by default for many games. It reads your real controller directly, which can make the real controller reach the game no matter what this software or HidHide does underneath it — there is no way for this software to reach into or override Steam's own input handling, since that's a different vendor's application state, not a plain OS setting. Turn it off for the specific game: Steam Library → right-click the game → Properties → Controller → set "Override for \<game\>" to **Disable Steam Input** (or turn it off globally in Steam Settings → Controller if you don't use Steam Input anywhere).
- **"Guide Button Focuses Steam"** — a separate, unrelated setting that only affects the Guide-button mode toggle specifically (see [below](#the-xboxguide-button--solved-and-confirmed-on-real-hardware)) — Steam Settings → Controller → General Controller Settings.

Seen on 2026-12-05 in War Dogs: with Steam Input on, Steam read a SCUF itself and handed the game its own second controller, so the game got double input even though the relay had hidden the real pad. Turning Steam Input off for the game fixed it.

These are independent of each other and can both be on at once, causing different-looking symptoms — check both if the real controller still seems to reach the game, or if the Guide button isn't toggling modes.

## The Xbox/Guide button — solved, and confirmed on real hardware

**Update:** this was originally written up as flatly impossible. Further digging found a real, working path, and it's now the **default** mode-toggle trigger for a fresh Xbox controller setup — the same status the PS button has for PlayStation controllers. Confirmed working end-to-end on real hardware on 2026-09-09, including through the official Xbox Wireless Adapter dongle: pressing Guide reliably toggles HOTAS/Normal mode, and the Windows Game Bar overlay does not open while doing it.

**Why it's harder than the PS button, mechanically:** `XINPUT_GAMEPAD`, the official, documented button-state structure Microsoft's XInput API returns, has no bit allocated for the Guide button at all — Windows reserves it exclusively for itself, to open the Xbox Game Bar overlay. That part of the original writeup was accurate. What was missed: Microsoft's `xinput1_4.dll` exports an undocumented sibling function, `XInputGetStateEx` (ordinal 100, no name, not in any header), with the exact same signature and shape as the normal one — except it does set a bit for the Guide button. It's real, stable, and used by other real, maintained projects (confirmed via [Xidi](https://github.com/samuelgr/Xidi), an XInput/DirectInput remapping library) — but it's genuinely unsupported by Microsoft, so this software treats its absence as a normal missing-optional-capability case, the same way it already handles `XInputSetState`/`XInputGetBatteryInformation` not being present.

**The actual blocker, and the fix:** even with `XInputGetStateEx`, the Guide bit doesn't reliably set at all while Windows' Xbox Game Bar is actively capturing that button — confirmed directly by an XInput library maintainer's own account of the exact same problem. The fix is a single registry value, `HKCU\SOFTWARE\Microsoft\GameBar\UseNexusForGameBarEnabled`, set to `0` for the session. This software does that automatically the moment an Xbox controller connects and the undocumented API is available — it reads whatever value was already there before touching it, and restores that exact value (not a guessed default) on every exit path (normal exit, Ctrl+C, or the controller disconnecting), the same discipline already used for HidHide's own cloak toggle. This is a real, visible side effect worth knowing about, which is exactly why it's documented here and in the generated ini file's own comments, not just silently done.

**A separate thing this software can't fix: Steam.** If Steam is running, it independently intercepts the Guide button to focus its own overlay — confirmed directly in Valve's own developer documentation, and completely unrelated to the Game Bar mechanism above (there's no registry key for it, and disabling one does not disable the other). See [Steam Input must be disabled](#steam-input-must-be-disabled) above.

**If you'd rather not use Guide:** set `button=back+start` (or any other combo) by hand — Back+Start is still fully supported, just no longer the automatic default for a fresh Xbox setup. A Back+Start press *is* still forwarded to whatever the game sees, same as any other button. That's deliberate. The PS button is never forwarded, and in HOTAS mode Guide isn't either.

### What about the Series controller's Share button?

Raised as a natural follow-up, and checked rather than assumed: **no**, Share does not work the same way. It was directly tested (by the same Xidi contributors) with Game Bar's capture already disabled, and Share still did nothing via `XInputGetStateEx` — its screenshot/clip-capture hook is a separate Windows 11 feature with no known API-level bypass. The one real, working way anyone has found to read Share is a completely different technique: opening a raw HID handle directly and reading one bit out of a 16-button HID collection that Windows secretly synthesizes for Xbox controllers (`Guide` = button 11, `Share` = button 12 in that same collection) — a real, working approach in one open-source fork, but a materially bigger undertaking (a dedicated raw-HID backend, mirroring the architecture already used for Sony controllers) than anything implemented here so far. Not attempted in this project yet.

## Wired Xbox and SCUF pads: hidden since v2.0.3

**Now:** a pad that shows up as a wired Xbox 360 pad is hidden since v2.0.3. That's a wired 360 pad, or a dongle that pretends to be one, like the SCUF Envision's. Such a pad reaches the game through its `XnaComposite` device, two levels above the HID part the relay used to hide (`HID …&IG_00` → `USB …&IG_00` → `XnaComposite`). HidHide can hide that device once it's switched on for that class. HidHide's official installer does that, and the relay does it itself since v2.0.1. Confirmed with a SCUF Envision dongle on 2026-12-05, not yet with an actual wired cable.

**One step for you:** Windows numbers these pads in the order they connect, and a hidden pad keeps its number. If your real pad connected first, it stays player 1, the relay's virtual pad becomes player 2, and a game that only listens to player 1 gets no controller. Since v2.0.4 the relay re-creates its virtual pad when the real one drops. So after Ready, unplug the pad, or its dongle, and plug it back in once. The window says **Replug it once so the game gets player 1** when it's needed.

**The original finding below was wrong.** Its test only hid the pad's HID part. It's kept for the record.

**Symptom:** with a wired Xbox controller, HOTAS mode may look like it's working on this tool's own dashboard while the actual game keeps reading the real controller directly and behaves like an ordinary gamepad. The PlayStation-disguise toggle (`V`) and button remapping (`M`) can be bypassed the same way.

**Root cause:** [HidHide](https://github.com/nefarius/HidHide) can only hide devices that enumerate under the generic Windows `HIDClass`. A directly wired Xbox-compatible controller does not — it enumerates under Microsoft's own `XnaComposite` device class, a different driver stack entirely, which HidHide has no ability to intercept. This was confirmed directly: with a wired controller and HidHide's cloak active, the controller's raw XInput identity kept reaching a test game the entire time, even though this tool's own virtual-device mute/live switching was working exactly as intended underneath. This is a Windows/driver-architecture fact about how that specific device class is implemented, not a missing configuration step or a bug in this project's own HidHide integration.

**What does work:** the identical controller, connected through a wireless dongle (the official Xbox Wireless Adapter, or the controller's own dongle if it has one) enumerates as a genuine `HIDClass` device instead, and HidHide can hide it exactly like any other controller — confirmed working. Plain, ordinary gamepad use (no HOTAS mode, no disguise toggle, no remapping) is completely unaffected by any of this either way, wired or not, since both the real and virtual device carry identical data regardless of whether hiding succeeds.

**If you're extending this code:** hide both the HID node and its `XnaComposite` ancestor, and make sure HidHide is in that class's `UpperFilters`. See `xbox_parent_of()` and `hidhide_class_filters()` in `src/hotas_relay.c`. (This paragraph used to say it couldn't be done. It can.)

### A second possible mitigation, for some third-party controllers specifically: switch it out of X-input mode

Researched as a follow-up ([tracking issue](https://github.com/spongebobmoviept-lab/RuthlessControllerRelay/issues/2#issuecomment-5599594269)) after realizing many third-party Xbox-compatible controllers (GameSir, 8BitDo, and similar) support a mode switch between "X-input mode" and a generic "D-input mode" — and the two modes aren't just interpreted differently by software, they're genuinely different USB identities at the firmware level.

**Confirmed with real evidence:** a real user's USB descriptor dump for a GameSir T4 Cyclone ([Linux `xpad` driver issue #273](https://github.com/paroj/xpad/issues/273)) shows the controller reports itself as `3537:1006 GameSir GameSir-Cyclone` (its own vendor identity) in D-input mode, versus `3537:1014 Microsoft Xbox 360 for Windows Controller` (a literal Xbox 360 descriptor spoof) in X-input mode. Only the second one binds to the `XnaComposite`/XUSB stack — the first should enumerate as plain `HIDClass`, hideable by HidHide like any other generic gamepad.

**This is a real, promising mechanism — but it is controller-model-specific, not a general "GameSir" or "any Xbox-compatible controller" fix:**
- Confirmed button-combo mode switches (no vendor software needed) exist for 8BitDo's Ultimate C (hold X+Home or B+Home while powering on) and Pro 2 (hold X or B while connecting the cable) — 8BitDo's own support pages, not third-hand claims.
- The GameSir T4 Cyclone is confirmed to support both modes (per the USB descriptor evidence above), but the exact button combo to switch it wasn't confirmed from an official source.
- **GameSir's own official manual for the G7 Pro / G7 SE — the exact model this project has actually been tested with — describes only wired / 2.4G / Bluetooth connection modes and a rear physical switch, with no X-input/D-input toggle mentioned at all.** This doesn't prove the G7 Pro lacks the capability, but it means this mitigation is *not* confirmed for the hardware this project's own testing has used. Don't assume it works for your specific controller without checking.
- **Real trade-off, not a strict upgrade:** community reports consistently indicate rumble does not work in D-input mode on 8BitDo controllers. Whether analog triggers still report correctly (vs. becoming digital buttons) in D-input mode is unconfirmed. This would very likely trade rumble for hideability, not get you both.
- No clean Windows API exists to detect which mode a connected controller is currently in — the only reliable method found is checking the enumerated VID/PID against a per-controller-model table of "native" vs. "Xbox-spoofed" IDs, built up from real confirmed data the same way every other device-matching table in this project was.

**If your controller supports this and you want to try it:** check whether your controller has a documented X-input/D-input switch (often a physical slide switch, or a button held while powering on/connecting), switch it, and confirm two things independently before relying on it: that HidHide can actually hide it in that mode, and that this project's generic DirectInput path reads its buttons/axes correctly (some third-party pads need trigger-axis correction the same way the DS4 originally did — see [docs/DEVELOPMENT_JOURNEY.md](DEVELOPMENT_JOURNEY.md)).

## Bluetooth PlayStation-controller rumble and LED output

**Symptom:** a DualShock 4 or DualSense connected over Bluetooth reports input perfectly, but cannot be made to rumble or change lightbar color from this tool. USB/wired connections for the identical controllers have both working correctly.

This was investigated more thoroughly than almost anything else in this project — real hardware testing across two entirely different Bluetooth radio chipsets, plus a source-level review of how other real, mature tools handle (or fail to handle) the exact same problem — and the conclusion was arrived at deliberately, not from giving up early. The actual failed attempt's real source code is preserved in [`experiments/bluetooth-ps-output-attempt-2026-09-09.c`](../experiments/bluetooth-ps-output-attempt-2026-09-09.c), clearly marked do-not-use, if you want to see exactly what was tried rather than just read about it.

### What was tried

**Two Win32 output APIs**, both tested against **two different Bluetooth adapters** (the machine's original internal radio, and a separately-added USB adapter using an entirely different chipset vendor, added specifically to rule out "this is one specific radio's quirk"):

| API | Original radio | Second, different-vendor radio |
|---|---|---|
| `HidD_SetOutputReport` | No crash, but the real controller never visibly reacts — Windows reports success on every call regardless | Identical: no crash, no visible effect, Windows still reports success |
| `WriteFile` | Destabilizes the Bluetooth link within seconds (rapid disconnect/reconnect cycling logged) | Identical destabilization — ruling out "this is specific to one radio chipset" |

Both APIs were tested with the output handle fully separate from the continuous input-reading handle, per this project's own confirmed rule that a second handle to the same physical wired device needs care (see [DEVELOPMENT_JOURNEY.md](DEVELOPMENT_JOURNEY.md)) — the Bluetooth-specific failure here is a distinct mechanism from that wired-handle finding, not the same bug appearing twice.

### What the research found

A review of [DS4Windows](https://github.com/Ryochan7/DS4Windows)'s actual current source (credited in full in [THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md)) found that project has **itself flip-flopped between these same two APIs for this exact case**, with an explicit source comment that DualSense "seems to only accept output data via the Interrupt endpoint" — i.e. `WriteFile`, not the control-transfer path `HidD_SetOutputReport` uses. DS4Windows's own issue tracker has real, still-open bug reports of Bluetooth rumble destabilizing connections, and the project's own approach is closer to *detecting and recovering from* an occasional freeze with a watchdog thread than reliably preventing one. Separately, `hidapi`'s own project wiki documents real, adapter-specific packet-drop behavior for exactly this class of Bluetooth HID output write, on Realtek/Intel-lineage radios specifically — which is why a second, different-chipset adapter was specifically sourced and tested here, rather than assuming the first result generalized.

A further review focused specifically on implementation pitfalls (event/`OVERLAPPED` object lifecycle bugs, device-removal races, and similar Win32-level mistakes that could produce exactly this symptom even with otherwise-correct code) turned up real evidence that the underlying stall may be a Bluetooth **control-channel handshake or power-management issue at the protocol level**, below where any Win32 API choice can reach — meaning a more careful or more "correct" implementation of either API might not fix this at all.

### Why this stays disabled rather than shipped as "usually works"

Every documented combination — both APIs, both radios, output handle kept fully separate from input as required — was tried on real hardware, and every single one either silently no-opped, destabilized the connection, or (per DS4Windows's own history) would require a watchdog-and-recover pattern rather than a real fix. Bluetooth input for both DS4 and DualSense is completely unaffected by any of this and remains fully reliable — this limitation is scoped specifically to the output direction.

**Current state, stated precisely:** the code path that would enable Bluetooth PS-controller output is never reached in the shipped build — the flag that marks an output handle as Bluetooth-backed is never set to true anywhere in the source, and the output handle itself stays uninitialized for any Bluetooth-connected controller. This is a deliberate design decision, not a disabled-but-almost-working feature.

**If you want to pick this up:** the most promising untried direction, based on the research above, is switching the Bluetooth input read loop to asynchronous (`OVERLAPPED`) I/O so a write can be issued without contending with a blocking read on the same handle — this specific combination was identified as worth trying but was not actually attempted or tested. Given the protocol-level evidence above, treat it as a real experiment with a real chance of still not working, not a known fix waiting to be typed in.

## HOTAS mode has no force feedback / vibration yet

**Symptom:** flying with a HOTAS setup in HOTAS mode, a sim's stall buffet, G-load, or trim-force effects produce no vibration on the controller at all, regardless of controller type. Normal-mode rumble (an ordinary gamepad game vibrating the controller) is completely unaffected — this is specifically about force feedback sent by a sim to a joystick.

**Why:** in HOTAS mode, the game reads the virtual joystick (vJoy), not the virtual gamepad — and the current build has no code that reads or acts on force-feedback data at all, even though vJoy itself is capable of carrying it. The virtual gamepad's own rumble-forwarding (the mechanism behind Normal-mode rumble) stays fully connected in HOTAS mode too, so if a game happens to also send ordinary gamepad rumble while flying, that would already come through — but a sim's actual joystick force feedback is a separate thing this build doesn't touch yet.

**Status:** an open idea with no date. Real DualSense HD-haptic support was tried on a separate, unreleased branch, and one problem is still unsolved. Tracked in [issue #10](https://github.com/spongebobmoviept-lab/RuthlessControllerRelay/issues/10).

## Anti-cheat

This section exists to give real, checked findings instead of either false reassurance or vague fear — it is not exhaustive, and it is deliberately written to be specific about how narrow the actual concern is.

### The baseline: these are legitimate, widely-used, properly signed drivers

Before getting into the one real risk area, it's worth being direct about what this *isn't*: this is not unsigned or sketchy kernel-level software. All three drivers (vJoy, HidHide, ViGEmBus) carry real Microsoft WHQL code-signing — confirmed directly via `Get-AuthenticodeSignature`, not assumed — meaning they've been through Microsoft's own hardware compatibility signing process, the same bar every legitimate Windows driver has to clear. They are also not obscure: ViGEmBus and HidHide together are the exact foundation [DS4Windows](https://github.com/Ryochan7/DS4Windows) is built on, a tool with an install base in the millions among people using PlayStation controllers on PC. vJoy specifically has been the standard virtual joystick for the flight-sim and sim-racing community for well over a decade — using it to feed a flight sim real joystick axes from a gamepad isn't working around anything; it's precisely the input method that entire genre of game is built to expect. None of this is a gray-area technique — it is normal, common, everyday tooling for a large existing community.

### This is not a keyboard/mouse interception tool

Raised specifically because of [a WARDOGS community discussion](https://www.reddit.com/r/WarDogs/comments/1w61gq5/guide_fly_with_mkb_or_controller_with_super/) mentioning that [Interception](https://github.com/oblitum/Interception) (the kernel-mode driver several keyboard/mouse-to-joystick remapping tools, including UCR, use to read and remap raw keystrokes) is something a WARDOGS developer said would be watched for — worth being precise about, since this project has nothing to do with that category of tool at all.

**Checked directly against the source, not assumed:** this project contains no `SetWindowsHookEx`, no low-level keyboard or mouse hook, and no kernel-level input filter of its own. It doesn't intercept or change your real keyboard or mouse, and since 2.0 it doesn't send any keyboard or mouse input either: there's no `SendInput`, `mouse_event`, `keybd_event` or `SetCursorPos` in it.

**Why that distinction matters:** Interception and tools built on it (UCR being the best-known) exist specifically to intercept and remap real keyboard/mouse input at the driver level — turning WASD-and-mouselook into synthesized joystick axes, for example. That's a meaningfully different, more invasive category than what this project does, which is exactly why some anti-cheat vendors watch for it specifically. This project reads a physical game **controller** through ordinary consumer APIs (XInput, DirectInput, raw HID) and passes it to a virtual joystick or gamepad. It never intercepts or remaps your real keyboard or mouse, and it has no keyboard or mouse output. The only thing it reads about the mouse is whether the cursor is showing, so the buttons for mapping the look axes can refuse to run while you're flying.

That said, this doesn't make the driver-presence concern below disappear — vJoy/HidHide/ViGEmBus are a separate, narrower category of thing some kernel-level anti-cheat scans watch for regardless of what a tool actually does with them. Read on for exactly what is and isn't confirmed about that.

### Free look and head tracking send no software input

Since 2.0, both go through the game's look axes on the virtual joystick, which you map on its own HOTAS screen. The movement comes from your real stick or your real head, not from anything aiming for you.

v1.1.0 to v1.4.1 held Left Alt and sent software mouse movement instead. One player whose head tracker moved the mouse has reported a ban for hacking, and the game studio's CEO said its detection may have seen it as inhuman mouse movement. That's why it's gone: [why we don't think 2.0 gets flagged](../README.md#no-mouse-no-keys).

Still, **some anti-cheat studies input patterns**, and a look axis following your head all the time isn't what most players' input looks like. There's no official rule or outcome yet, so nobody can promise it's safe. It's your call. Turning free look off (the Look page, `F` in the console, or `freelook=off`) stops all of it. `--uninstall` isn't needed for that.

### The actual risk, scoped precisely

The real exception is a specific category of software: **kernel-level anti-cheat systems in competitive multiplayer games.** Some (not most) of these actively scan for driver-level input tools and will refuse to launch, or flag the session, if they detect ViGEmBus and/or HidHide running — not because anything about how this project uses them is malicious, but because a kernel-level scan generally can't distinguish "flight-sim controller relay" from "cheat input injector" at the driver-presence level, so some anti-cheat vendors choose to block the whole category rather than try to tell them apart. This is a property of a narrow slice of games, not of this tool, and it has zero bearing on single-player games, most multiplayer games (most don't run kernel-level anti-cheat at all), or HOTAS/flight-sim use specifically, which is exactly the case this project was built for in the first place.

**One real, specific, confirmed case, so nobody has to guess or extrapolate:** Battlefield 6's "Javelin" anti-cheat has been confirmed to refuse to launch with ViGEmBus-based tools running, with community reports of also blocking HidHide. Worth noting: BF6 doesn't actually need this tool anyway, since it has confirmed native DualSense support (including over Bluetooth) — so this specific case isn't really a limitation in practice, just a data point. DualShock 4 (older PS4 controller) native support in BF6 wasn't specifically confirmed either way at the time of writing — if that matters to you, test directly (plug the controller in with nothing from this project running) before assuming either way.

**Genuinely uncertain, stated honestly rather than guessed at:** Call of Duty's Ricochet anti-cheat's publicly stated detection focus is on hardware that changes what input *means* (Cronus-style auto-recoil/aim-assist tools) — which this project does not do, since it doesn't add recoil control or aim help — but no source was found that either confirms or rules out ViGEmBus/HidHide specifically for Ricochet. Don't take the absence of a confirmed problem as confirmation of safety here; it's genuinely unknown.

**vJoy specifically looks meaningfully lower-risk than the hiding/virtual-gamepad pieces.** No confirmed blocking reports were found anywhere for vJoy itself — consistent with it being long-established, foundational tooling across an entire game genre rather than something anti-cheat vendors have reason to specifically target. The confirmed risk area is specifically the device-hiding (HidHide) and fake-gamepad (ViGEmBus) pieces. Both stay active in HOTAS mode too, so HOTAS-only use doesn't avoid them.

### What to actually do about it

If you're using this for a single-player sim, or any multiplayer game without kernel-level anti-cheat, the driver concerns above don't need a second thought. Free look and head tracking are a separate call, see above. If you're about to play something you're specifically unsure about: check that game's own community/support channels for known compatibility first, and if in doubt, use the built-in `--uninstall` beforehand — a real, complete removal of all three drivers in one step, since a driver-enumeration scan can in principle see an installed-but-currently-unused driver even if this tool simply isn't running at the time. "Just don't run it" isn't quite the same guarantee as "it isn't installed," and making the latter just as easy costs nothing.
