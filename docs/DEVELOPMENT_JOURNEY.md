# The development journey

This is not a changelog. It's a write-up of *why* this project exists, why it's built the way it is, how it was tested, and — in detail — every real failure encountered on the way here, including the ones that turned out to be wrong turns. The goal is that nobody who builds on this code has to rediscover the same holes by hand.

Everything below happened on real hardware, verified with real logs and real captured data. Where something was guessed instead of confirmed, that's said explicitly, because guessing is exactly what caused several of the bugs described here.

## Table of contents

- [Where this started](#where-this-started)
- [Why C](#why-c)
- [Core architecture](#core-architecture)
- [Testing methodology](#testing-methodology)
- [Lessons from the field, in order](#lessons-from-the-field-in-order)
- [What works and what doesn't](#what-works-and-what-doesnt)
- [Credit](#credit)

## Where this started

The motivating problem was narrow: a flight-sim-style game (originally, a specific title needing HOTAS-style joystick axis binding) has no native way to accept a regular gamepad's sticks as joystick axes. Windows treats "gamepad" (XInput/DirectInput) and "joystick" (also DirectInput, but a distinct device class most flight sims specifically look for) as different things, and there was no clean, single tool that could take a real PlayStation or Xbox controller and present it as a virtual joystick to one game while still behaving like a normal controller everywhere else — live-switchable, without a reboot or an unplug/replug cycle.

That narrow problem grew, over the course of real testing, into a broader one worth solving properly: reliably supporting whatever controller someone actually owns (PS4, PS5, Xbox, wired or wireless), with full rumble/LED/battery feedback wherever the hardware and connection type genuinely allow it, and doing it safely enough to hand to other people who are not developers and won't be debugging it themselves.

## Why C

A few concrete reasons, not just a stylistic preference:

- **Direct driver/Win32 API access.** Every piece of this — `SetupDiCreateDeviceInfoA` for creating root-enumerated devices, `HidD_*` for raw HID I/O, vJoy's C SDK, ViGEmClient's C ABI, `SRSetRestorePointW`, the registry APIs used to clean up HidHide's filter registration — is a native Win32/C API. Nothing here needs a managed runtime's marshaling layer in between.
- **Latency.** This runs a Sleep-free polling loop reading a controller at whatever rate the hardware allows, translating that into virtual-device writes, for as long as a game session lasts. A garbage-collected runtime's pause characteristics are a bad fit for a loop that's specifically tuned to avoid unnecessary work per iteration (see [Testing methodology](#testing-methodology) below for how seriously that tuning was taken).
- **Minimal runtime footprint for the audience.** This is meant to be handed to a non-developer friend as a single .exe that just runs. A native, statically-linkable build with no separate runtime installation requirement (built via [zig cc](https://ziglang.org/), a self-contained cross-compiling C/C++ toolchain — no Visual Studio install needed even on the build machine) matches that goal directly.
- **It matches its dependencies.** ViGEmClient is a C++ library with a C-callable ABI; vJoy's SDK is a plain C DLL interface. There's no impedance mismatch to manage.

## Core architecture

The single sentence version: **hide the real controller from every app but this one, then route data into whichever virtual device the game is supposed to see — never by adding or removing devices live, only by changing which one is currently receiving real data.**

Concretely, three independent pieces of driver engineering (all credited in full in [THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md)) are combined:

1. **[vJoy](https://github.com/shauleiz/vJoy)** provides a virtual joystick device. A flight-sim's own axis-binding screen points at this, not at the real controller.
2. **[ViGEmBus](https://github.com/nefarius/ViGEmBus)** (via **[ViGEmClient](https://github.com/nefarius/ViGEmClient)**) provides a virtual Xbox 360 or DualShock 4 gamepad — the game's choice, live-switchable — for any game that just wants a normal controller.
3. **[HidHide](https://github.com/nefarius/HidHide)** hides the real physical controller from every process except this relay, for the entire time it's connected, in both modes. This is the single most important invariant in the whole design (see the incident below where it briefly wasn't) — a game must never be able to see the real controller *and* a virtual one simultaneously, since that's exactly the "mixed input" problem this whole architecture exists to prevent.

Both virtual devices are created once at startup and stay present for the entire session; only *which one is currently receiving real data* changes when the mode toggle fires. Device presence is never toggled live, because both HidHide and games in general handle live device add/remove far less reliably than they handle "this device has just gone quiet."

## Testing methodology

A few rules emerged, the hard way, over the course of this project, and were then followed deliberately for the rest of it:

- **Get real data before writing a parser.** Every raw-HID report layout in this project (DS4 Bluetooth, DualSense Bluetooth, DualSense USB, rumble/LED output reports for all four connection combinations) was confirmed against either real captured hardware data (a dedicated capture tool logging tens of thousands of live report samples while buttons/sticks were actively exercised) or real, working reference source (the Linux kernel's `hid-playstation.c`, DS4Windows's actual C# source — see [THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md)) — never guessed from a spec sheet alone. Every single time a byte offset or bit was guessed instead, it was wrong (see the DualSense wired field-order bug and the original rumble/LED byte-layout guess below).
- **One change at a time, checkpoint before anything risky.** Full source snapshots were taken before any experiment with a real chance of regressing already-working, hardware-verified behavior, specifically so a bad experiment could be reverted to a known-good byte-identical state rather than trying to hand-undo it.
- **Real hardware over Windows Sandbox, for anything past install/uninstall.** Windows Sandbox was used — successfully — to prove the driver *install chain* works from a genuinely clean machine. It cannot do USB/HID passthrough at all, so it is structurally useless for verifying anything about actual controller input, hiding, or rumble. It also can't validate anything that depends on surviving a real reboot cycle, which is exactly the gap that let the worst incident in this project's history (below) go undetected until it happened on a real machine.
- **Revert immediately on any sign of instability, no exceptions.** Several experiments below (a second Bluetooth output handle, `WriteFile` for Bluetooth PS-controller output) were reverted the moment real-hardware testing showed instability, even when the underlying theory was reasonable and even when reverting meant leaving a feature unfinished.
- **Trust the OS's own logs over your own code's self-reported success.** The System Restore point bug below was only found by cross-checking Windows' own Event Viewer against this project's own success/failure reporting — which turned out to be wrong.

## Lessons from the field, in order

### The Bluetooth DS4 "no input at all" mystery → a new raw-HID input backend

A real DualShock 4 over Bluetooth (never USB or a dongle) defaults to sending a drastically reduced input report with almost no usable data. The fix for that part is well-documented in the community: read Feature Report `0x05` once to switch the controller into sending its full report. That alone was **not sufficient** — DirectInput's own HID-to-joystick translation simply cannot correctly parse the resulting large (547-byte) Bluetooth report; raw HID reads of the identical physical device showed live, correctly-changing data while DirectInput stayed frozen at all-zeros the entire time. This is a legacy DirectInput limitation, not anything wrong with the wake-up step or the controller — and exactly why community tools bypass DirectInput entirely for this case.

**Fix:** a dedicated raw-HID input backend that opens the device directly, performs the wake-up read, and parses the report itself — confirmed byte offsets (sticks, dpad+face buttons, shoulders, PS+touchpad+counter, triggers) checked against real captured data. DirectInput is still used for every case it already handles correctly (wired/dongle DS4, Xbox controllers, generic HOTAS devices) — this path only activates for the specific large-report Bluetooth case that was actually broken.

Two related bugs surfaced during the same real-hardware test round and were fixed immediately: a 16-bit signed integer overflow when negating a stick value sitting at its most-negative representable value (fixed by widening to `int` before negating and clamping), and a vJoy-specific left-stick inversion that turned out to only affect the Y axis, not X — confirmed by testing both directions independently rather than assuming symmetry.

### `capture_dualsense_raw()` and reverse-engineering DualSense over Bluetooth properly

Rather than guess DualSense's report layout by analogy to DS4, a dedicated capture tool logged roughly 17,500 real, live-changing Bluetooth HID reports while sticks and every button were cycled by hand. The resulting 78-byte report layout (stick axes, d-pad + face buttons, shoulders/triggers-digital, PS/touchpad + a report counter, analog triggers) was then implemented and confirmed correct against the same live data.

Two mistakes were made and caught during this same pass, worth remembering for anyone extending this further: sending DS4's Feature Report `0x05` wake-up probe "just to see" against a DualSense not only failed outright (DualSense doesn't recognize it) but appeared to destabilize the Bluetooth connection — removed entirely once DualSense's own `InputReportByteLength` was confirmed to already come back correctly without it. Separately, a capture tool's `ReadFile` failures were originally swallowed completely silently, meaning a full capture run could produce zero output with zero explanation — logging the real `GetLastError()` surfaced `ERROR_DEVICE_NOT_CONNECTED`, which is what correctly led to diagnosing DualSense's power-save idle-timeout behavior (below) instead of continuing to guess blindly.

### DualSense Bluetooth idle-timeout and the keep-alive discovery

On battery power alone, a DualSense's Bluetooth connection would go idle after a few seconds if nothing ever sent it an output report — confirmed directly: pressing the PS button wakes the lightbar for a few seconds, usable during that window, then it goes idle again. The fix is a single output report (report ID `0x31`, Sony's documented Bluetooth output report ID for this controller family) sent once at connection time, which alone "claims" the connection and stops the drop into idle — later hardened into a small standalone always-running keep-alive utility that re-sends this every few seconds, which also transparently handles the controller being power-cycled or re-paired mid-session with no reconnect-event detection needed at all.

### The out-of-bounds write in button remapping

The button-remap flow's button-capture helper could return a raw combined bitmask that matched no valid remap-table slot (e.g. a face button held alongside a trigger resting just past its click threshold) — and the code that consumed that result wrote to the resulting array index (`-1`) completely unconditionally, corrupting adjacent memory. Fixed at the root (the capture functions now only ever return a mask that maps to exactly one recognized slot; anything ambiguous is silently ignored and capture keeps waiting) with a defensive bounds check added at the write site too, specifically so this class of bug can't silently return even if some future caller bypasses the capture helpers.

### `setup_ds4_raw_hid()` matching the wrong Sony device entirely

The original raw-HID device matcher looked for "any Sony-vendor HID device with a large input report" — which also matches a DualSense or a PSVR2 Sense controller, both genuinely Sony-vendor devices with large reports but different report IDs entirely. Getting the wrong one meant the very first read failed, the connection tore down, and the exact same wrong device got grabbed again on the next attempt — an effectively unthrottled connect/disconnect loop with no visible error. Fixed by matching on the actual DS4 product IDs specifically, not vendor ID alone. **The lesson generalizes:** matching hardware by vendor ID alone is only ever safe when you've actually enumerated every device family that vendor ID covers.

### The critical incident: an uninstall step bricked keyboard and mouse system-wide

This is the single most serious failure in this project's history, and it's documented here in full because the failure mode is genuinely non-obvious and worth understanding if you're building anything that installs a Windows filter driver.

**What happened:** after running an uninstall step that removed HidHide's driver service and package, a real machine's keyboard and mouse stopped responding *entirely* — not just to this tool, to the whole operating system. No input at the login screen, in Safe Mode, or in the Windows Recovery Environment. BIOS-level input worked fine, ruling out a hardware fault. Recovery required building a bootable Windows installer USB on a separate machine, booting into it, loading the affected machine's offline SYSTEM registry hive, and by hand finding and deleting orphaned `UpperFilters`/`LowerFilters` registry values still pointing at the now-removed `HidHide` driver on the generic Microsoft HID device class (plus two other device-setup-class GUIDs) — roughly an hour of high-stakes manual recovery work, with no System Restore point available as a fallback at the time.

**Root cause:** HidHide's installer registers its driver as an `UpperFilters` entry on the device setup classes it needs to filter (the installer, not the driver package; see [HidHide was installed but never switched on](#hidhide-was-installed-but-never-switched-on-v201)) — including the *generic* HID class, which keyboards and mice also route through at a lower level (`kbdhid.sys`/`mouhid.sys` sit on top of the exact same `hidclass.sys` stack a game controller does). The original uninstall logic only ever removed HidHide's *service* and *driver package* — it never released that class-level filter registration. With the driver binary gone but the device class still configured to load it, Windows tried to load a now-nonexistent filter driver on every single boot, before login even runs — which blocks all keyboard/mouse input at the OS level, and neither Safe Mode nor WinRE helps, since both use the identical driver stack.

This exact gap had already been flagged once, in an earlier code-review pass, and wrongly rated as a *minor* issue — logged as roughly "if driver removal partially fails, the controller could stay hidden." That severity call was wrong, and the reason it was wrong is the actual lesson: **any gap in how a class-level HID filter driver gets uninstalled should default to high severity, because the blast radius is never scoped to the one device you're managing — it's the shared HID class stack every keyboard and mouse on the machine depends on too.**

**The fix, in full:**
- A registry-cleanup routine walks every subkey of the Windows device-class control registry, and for each one's `UpperFilters`/`LowerFilters` value, removes *only* the literal string `"HidHide"` (case-insensitive) — rewriting the value with every other entry preserved untouched (so an unrelated filter driver already present on the machine is never touched), or deleting the value outright if `HidHide` was the only entry. This is exactly the fix that previously had to be done by hand through an offline registry hive, now automated and scoped to nothing but that one literal string.
- A separate, read-only verification pass re-scans the same registry path afterward and explicitly confirms zero leftover references before ever suggesting a reboot — an uninstall that can't verify its own cleanup now says so loudly instead of silently inviting a reboot into the same failure.
- A plain "ask HidHide to stop enforcing while its driver can still respond properly" step (its own supported, documented mechanism) now runs first, as real defense-in-depth alongside the registry fix, not a replacement for it.
- A standalone, always-available, zero-elevation-required diagnostic command lets anyone independently check whether their own machine currently has any leftover HidHide filter-driver registry reference at all, without needing to trust this write-up or run a full uninstall to find out.
- **Windows Sandbox testing, however many times it's run, cannot catch this class of bug.** Sandbox is fresh every session and never persists a real reboot cycle after a real uninstall — this exact failure mode is structurally invisible to it, no matter how many Sandbox runs pass cleanly. That's now a standing rule for testing anything that touches a device-class filter registration.

**A mandatory Windows System Restore point before any install/uninstall action was added directly in response to this incident** — real, general-purpose OS-level rollback, as a second line of defense on top of the specific fix above, for whatever this class of tool gets wrong *next* that hasn't been found yet. Building that feature surfaced two more real bugs worth recording: the restore-point API has no timeout of its own and hung indefinitely on its very first real invocation on a machine that had never created a restore point before (fixed by moving the call to a worker thread with an enforced timeout); and a genuinely successful restore point could come back with sequence number `0`, which the original code wrongly treated as a failure sentinel (fixed by using `-1` as the actual failure sentinel and trusting the API's own status flag instead of the returned sequence number) — a bug only found by cross-checking Windows' own Event Viewer against this code's self-reported result, which is the reason "trust the OS's own logs" is listed as a standing testing rule above.

### Hiding was briefly, wrongly, tied to the mode toggle instead of connect/disconnect

The permanent, core invariant of this entire project is: the real controller is hidden from every app but this relay for the whole time it's connected, in *both* HOTAS and Normal mode — the mode toggle must only ever decide which *virtual* device is receiving real data, never whether the real hardware is hidden. An early implementation got this backwards: "Normal mode" literally meant cloak-off, i.e. the real controller fully visible to whatever game was running — exactly the "game sees the raw controller and a virtual one simultaneously" problem this whole design exists to prevent, and it survived multiple test rounds before being caught. Fixed by decoupling the two completely: hiding turns on once, the moment a controller is detected, and only turns back off when the relay actually stops — the mode toggle became a pure in-memory flag flip with no HidHide calls in it at all.

### vJoy devices silently accumulating across sessions

Repeated install/uninstall/reinstall testing left *two* duplicate, fully-functional vJoy device entries in Device Manager — nothing had ever cleaned up an old device instance before creating a new one. Manually removing one via the standard OS device-removal path itself left a child device orphaned in an "Unknown" state — direct proof that even the standard removal path doesn't fully cascade-clean in every case. The fix: a self-heal step that destroys every vJoy-identified device (matched broadly enough to catch both the root bus device and any stray orphaned child, found only after an initial version that matched too narrowly missed exactly this) at the *start* of every launch, before creating a fresh one — plus the same cleanup on every clean exit path (normal exit, fatal error, Ctrl+C, console close, logoff, shutdown). The stated guarantee is deliberately precise: a single exit-time cleanup can never be 100% relied upon (a hard crash or power loss skips it entirely) — the real guarantee is that a stale device from an unclean previous session can never survive past the *next* launch, and can never multiply.

### Two threading/memory-safety bugs found by a dedicated review pass, not by symptoms

A focused code-review pass (deliberately run before shipping, independent of any specific bug report) found two real concurrency bugs that hadn't yet produced an observed symptom:

- **A real double-free race** between the Ctrl+C handler (which fires on its own OS-spawned thread at any time) and the main loop's own end-of-session cleanup, both able to tear down the same virtual-controller client/target simultaneously if a disconnect and a Ctrl+C happened close together. Fixed with a proper critical section guarding both teardown and the per-frame device-write path.
- **Worker threads writing into stack memory that had already been freed.** Two different "run this blocking call on a worker thread with a timeout, and abandon the thread if it doesn't finish in time" patterns (the System Restore point calls, and a keep-alive diagnostic tool) passed a *stack-local* struct into the worker thread. On the timeout path, the calling function returns and its stack frame becomes invalid — but the abandoned thread is still running, and whenever its blocking call eventually completes (seconds or minutes later), it writes through what is now a dangling pointer into whatever currently occupies that stack address. This is exactly the kind of bug that produces a bizarre, seemingly unrelated crash report far later — fixed by heap-allocating those structs instead, and deliberately (and explicitly) leaking the allocation on the abandon path rather than risk freeing memory a zombie thread might still touch.

### Rumble, LED, and battery: reverse-engineered from real working source, not guessed

An initial attempt at PS-controller output (guessed byte offsets, based on incomplete public documentation) failed outright — `HidD_SetOutputReport` returned a generic failure code, and switching to a plain `WriteFile` call transported the bytes successfully but produced no visible effect on the real controller, because the guessed offsets themselves were wrong. The fix was to stop guessing and cross-reference two independent, real, working implementations: the Linux kernel's `hid-playstation.c` driver and DS4Windows's actual C# source (both credited in [THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md)). That produced the exact, confirmed byte layouts for all four real combinations (DualSense USB, DualSense Bluetooth with its required CRC32 checksum, DS4 USB, DS4 Bluetooth) — each one worked immediately once implemented from a *confirmed* layout instead of a guessed one.

### A HidHide registration bug hid every controller on the machine at once

HidHide's own hide-list is additive and persists across process launches — it is not per-session state, which is a real, non-obvious property of how the driver works. A registration routine that only ever *added* to that list, without ever removing a stale entry, silently accumulated five separate hidden devices over the course of repeated connect/reconnect testing during the rumble work above — at which point every controller on the machine simultaneously stopped producing any input at all, system-wide, with zero warning. Fixed by having the same registration routine also unhide every entry that isn't the exact device path currently being (re-)registered, every time it runs. **Any future change to HidHide registration logic should be treated as a standing risk area for this exact failure mode.**

### The all-night freeze: a plausible theory that was completely wrong, and the real cause underneath it

This is the longest single debugging thread in the project's history, and it's worth reading in full because the eventual root cause had nothing to do with the feature being worked on at the time.

Adding rumble/LED output for PS controllers meant opening a second HID handle (for writing) alongside the handle already continuously reading input. The moment that second handle existed, live input froze solid — connects once, reads successfully exactly once, then never again, with no disconnect ever detected — identically across every input backend (DirectInput, and both raw-HID Bluetooth backends), regardless of whether the second handle was ever actually written to. This looked, reasonably, like a Windows/driver-stack limitation around opening a second handle to the same physical HID device while continuously reading from the first — and the fix applied at the time (remove the second-handle code entirely, accept that rumble/LED output isn't possible while input is being read from the same device) was reasonable *and correct as a description of what was tested*, but it turned out not to be the actual cause of the freeze at all.

**The freeze persisted even after every single line of the new rumble/LED code was fully reverted or disabled**, in a build with zero new code active — which is the only reason the real cause was ever found: a wired controller still froze, disproving the entire night's leading theory outright. The real clue had been quietly visible the whole time: Windows' own Game Controllers panel showed *two* duplicate entries for the one physical controller. A dedicated diagnostic tool that enumerated every matching DirectInput instance (instead of just the first, which is what the normal connection code had always done) confirmed it: two separate DirectInput instances existed for the one physical device, identical name/VID/PID, and one of them was a stale "ghost" node that could be successfully acquired and read forever but only ever returned the exact resting/center value of every axis — while the other was the real, live device. The leading theory for how the ghost node appeared: the same night's extensive raw-HID open/close and Bluetooth connect/disconnect churn from the rumble/LED testing itself — meaning the feature work likely *did* cause the bug, just not through the mechanism (a second handle) that had absorbed the entire night's attention while it was happening.

**Fix:** device enumeration now collects every matching candidate instead of stopping at the first, and when more than one exists, each candidate is acquired and given a short window to prove it emits at least one real HID data event — a genuine controller emits periodic reports at its normal rate even sitting perfectly still; a dead ghost node never does, no matter how long you wait. The first candidate that proves live wins.

**A second, closely related bug was found immediately while verifying the first fix**: HidHide's own device listing had the exact same "grab the first match" policy, and showed the identical class of duplicate — a stale Bluetooth device record that Windows still reports as "present" even though the controller is now connected over USB (a Bluetooth pairing record doesn't get removed just because the radio link isn't currently active). The tool had been silently hiding the *stale Bluetooth path* the entire time, leaving the real, currently-connected USB controller's HID interface completely unhidden and visible to every other application — silently defeating the entire point of HidHide for a plugged-in controller. Fixed by preferring a USB-rooted device path over a Bluetooth-rooted one when both are present.

**The general lesson, stated as a standing rule**: when a "nothing changed but it broke" bug shows up, check for duplicate device enumeration — in DirectInput's own listing *and* in HidHide's — before assuming the most recently-touched code is the cause. A whole night was spent correctly diagnosing and fixing one real bug (the second-handle freeze theory) while the actually-reported symptom had a completely different, unrelated cause the entire time.

### Re-testing wired PS-controller output after the real freeze cause was found

With the actual freeze root-caused to a stale ghost device rather than a second HID handle, it became worth re-testing whether a second, write-only (not read-write) handle for output could coexist safely with input on a *wired* connection specifically — a distinct, previously-untested mechanism from what had originally been blamed. It could: verified with continuous live input showing zero disruption, real lightbar color changes observed on the physical controller, and a deliberate two-minute stress test where a completely separate third process hammered the same physical device with 6,000 additional writes at roughly 50/second while the relay's own input logging kept showing continuous, live, correctly-changing values for the entire duration with zero freeze.

**Bluetooth PS-controller output remained disabled** even after this — the wired case's fix (a second handle, opened correctly) doesn't address what turned out to be a genuinely different failure mechanism specific to the Bluetooth transport, described in full in [docs/KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md).

### HidHide's JSON output has a real parsing gotcha, and two Xbox-specific bugs followed from it

HidHide's own device-listing command produces JSON-like text output. A parser that carved that output into per-device chunks by finding the next occurrence of a `"present"` field had a subtle bug: a device's `"friendlyName"` field appears in the output *before* that same device's `"present"` field — meaning the friendly name belonging to the *next* device in the list leaks backward into the *current* device's parsed chunk. When that next device happened to be vJoy's own entry (identifiable by its vendor string, itself just vJoy's author's name embedded in the driver, matching the credit in [THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md)), a perfectly real, connected, gaming-capable Xbox controller got wrongly excluded as "that's actually vJoy" and its hiding registration was silently skipped. Fixed by also stopping each parsed chunk at the next `"friendlyName"` occurrence, whichever field comes first.

A second, related bug surfaced immediately once the first was fixed: retrying a failed hide-registration from the main loop, on a timer, could end up finding and hiding **ViGEmBus's own freshly-created virtual gamepad** instead of the real controller — a virtual Xbox-type target and a real Xbox-compatible controller both present, from the outside, as plausible "connected gaming device" entries with the same vendor/product shape, and nothing in the original matching logic could tell them apart once both existed. Fixed by moving the retry to run *before* the virtual target is created at all, so nothing exists yet to be confused with the real device.

### DS4-style rumble forwarding: a blocking call that only completes once a game sends data

Re-enabling rumble/LED forwarding for a DS4-emulated virtual pad — using the library's manually-polled "get current output state" call from the main input loop — froze wired PS5 input solid. Reading the client library's own source explained why: that call's underlying mechanism only completes once a real game actually sends a new output report, and it was being waited on with no timeout, on the same thread as the input read/relay loop. With no real game driving it during a manual test, the wait never completed and the whole relay hung on the very first call.

**Fix:** switch to the library's notification-callback API instead, which spawns its own internal background thread to perform that same blocking wait and only invokes a callback once a real notification genuinely arrives — never blocking the calling thread at all. (A related, easy-to-miss testing gotcha: a synthetic test tool driving the virtual pad directly, rather than a real game, needs to send output via `WriteFile` specifically — `HidD_SetOutputReport` is accepted by Windows without any error, but the virtual-gamepad driver's own notification mechanism never reflects values sent that way. A test tool that "succeeds" with the wrong API can waste real debugging time looking for a bug that isn't there.)

### Moving wired PS controllers onto a single shared input/output handle

Earlier work had already established that opening a *second* HID handle to the same wired PS controller — regardless of read/write mode — carries real risk (see the all-night freeze above; that specific finding was actually a false lead, but a genuinely separate, confirmed-safe re-test of a write-only second handle came later). The cleanest architecture, and the one real community tools for this exact problem (DS4Windows among them) use, is a single handle opened once with both read and write access, used for both the continuous input loop and for output writes.

Implementing this uncovered one more real bug: DualSense's wired USB report has a **genuinely different field order** than its own already-confirmed Bluetooth report — sticks and triggers, then a frame counter, then face buttons and d-pad, then shoulders, then PS/touchpad — not the same field order as the Bluetooth layout, and not the same as DS4's layout either. Guessing that the wired layout would match either of those failed immediately (buttons registered scrambled) and was only fixed by checking DS4Windows's real current source for the actual field order rather than continuing to guess.

### Bluetooth PS-controller rumble/LED output: investigated exhaustively, and deliberately left unsolved

This deserves its own detailed treatment — see **[docs/KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md)** for the full account, including testing across two entirely different Bluetooth radio chipsets and a from-source review of how other real tools handle (or fail to handle) the exact same problem. The short version: this was not abandoned from lack of trying. It's a genuine, currently-unsolved, community-wide problem, and Bluetooth PS-controller output stays disabled by design rather than shipped in a state that silently drops packets or destabilizes a Bluetooth link.

### The PS button as a mode-toggle trigger, and a smart first-run default

Raised as a direct question: since no game binds an action to the PS button (it conventionally just opens a system overlay), could it be used as the mode-toggle trigger instead of a standard button combo — and would that be genuinely safer than something like Back+Start, which, while chosen specifically because almost no game binds it either, is still a combo of two otherwise-ordinary buttons?

Checking `vigem_update()` (the function that builds what the game actually receives on the emulated gamepad) directly answered part of this: it only ever reads from the standard XInput-shaped button bitmask, and the PS button's pressed state has always lived in a separate variable specifically because it doesn't fit that bitmask. **The PS button was already completely invisible to whatever a game sees on the virtual gamepad in Normal mode, with zero code changes needed** — a nice example of an existing design decision (keeping PS/touchpad state outside the standard bitmask, made for an unrelated reason — see the DS4 PS button/touchpad support work) turning out to also solve a problem it wasn't originally built for.

What was actually missing was narrower: the toggle-combo mechanism only recognized the standard XInput button set, because it was checked against `gp.wButtons` alone and parsed through its own separate, deliberately narrower table (`NAMED_BUTTONS`) than the one the button-remap system used (`NAMED_PHYS`, which already included the PS button, touchpad, and trigger clicks). The fix consolidated the two: the toggle combo now shares `NAMED_PHYS` and is checked against the same combined wButtons+trigger+PS+touchpad mask the button-remap capture flow already built, removing a redundant table rather than extending two tables in parallel. `g_toggle_button_mask` widened from a 16-bit `WORD` to a 32-bit `DWORD` to hold the extra bits (`PHYS_PS_BUTTON`/`PHYS_TOUCHPAD` live at bits 18/19, well outside the 16-bit XInput button range, so there's no collision).

One more real behavior was added on top, not just "make it parseable": when the PS button (or touchpad) is configured as the toggle, a press of it is now explicitly excluded from also being forwarded as a normal vJoy button — otherwise pressing it to switch modes would simultaneously fire whatever vJoy button it happens to be mapped to (PS is vJoy button 17 by default), a confusing double-duty press. This is scoped narrowly to just the PS button and touchpad specifically — standard buttons like Back and Start still work as ordinary vJoy buttons even while also serving as the toggle combo, exactly as they always have, since changing that more broadly wasn't asked for and carries real risk of surprising an existing setup that relies on the current behavior.

**A smart first-run default was added as a follow-up**, since a global hardcoded default can't be "the PS button" for everyone — at the time this was built, an Xbox controller had no known equivalent button this software could see at all, so defaulting everyone to the PS button would have silently stranded Xbox-only users with no controller-side toggle. Instead: a genuinely fresh install (no config file exists yet) defers the real decision until the very first controller actually connects, then upgrades the default to the PS button if that first controller is a real PlayStation pad. This decision fires at most once, ever, and is skipped entirely the moment a config file already exists for any reason (a previous run's decision, or a friend's own hand-edited or `R`-captured choice) — an existing setup is never silently overridden. (This same mechanism was extended to also cover Xbox's own Guide button once that became possible — see the next section.)

**Verification, stated honestly at the time:** the parsing/formatting/config-round-trip logic for this was covered by new cases in `--test-config` (a real, runnable regression test, not just code review — see [Testing methodology](#testing-methodology)), and the full build compiled clean with zero warnings. The live behavior on real hardware was confirmed shortly after, in the very next piece of work below.

### The Xbox Guide button: found real, working, undocumented API access — then confirmed it on real hardware

Raised directly: since no game binds an action to the PS button, and it turned out to already be invisible to whatever the game sees, could the same trick apply to Xbox's own equivalent — the Guide/Xbox-logo button? The honest first answer was no: `XINPUT_GAMEPAD`, the official documented button structure, genuinely has no bit for it, and that fact doesn't change no matter how the controller is connected.

That would have been the end of it, except a further check turned up something real: `xinput1_4.dll` exports an undocumented sibling function to `XInputGetState`, reachable only by ordinal number 100 (no name, no header, not in any Microsoft documentation), with the identical `XINPUT_STATE` signature — except it sets an extra bit for the Guide button. It's not a rumor: a real, currently-maintained XInput/DirectInput remapping library ([Xidi](https://github.com/samuelgr/Xidi)) uses exactly this, and its maintainer's own account of building it surfaced the actual remaining blocker directly: the bit doesn't reliably set at all while Windows' own Xbox Game Bar is actively capturing that button for its overlay. The fix for that turned out to be a single, narrow, per-user registry value (`HKCU\SOFTWARE\Microsoft\GameBar\UseNexusForGameBarEnabled`), toggleable with no admin rights beyond what this software already has, and safely reversible — read the existing value before ever touching it, restore exactly that value (not a guessed default) on every exit path, the same discipline HidHide's own cloak toggle already used.

A closely related question — could the same approach unlock the newer Xbox Series controller's Share button too? — got a real, checked answer rather than an assumption: no. It was directly tested (by the same Xidi contributors, with Game Bar's capture already disabled) and Share still doesn't respond via the undocumented API at all; its screenshot/clip-capture behavior is a separate Windows 11 feature with no known bypass. The one real, working way anyone has found to read Share is a completely different technique — opening a raw HID handle directly and reading a bit out of a 16-button HID collection Windows secretly synthesizes for Xbox controllers (where Guide is button 11 and Share is button 12) — a real approach used in one open-source fork, but a meaningfully bigger undertaking (a dedicated raw-HID backend, mirroring the architecture already used for Sony controllers) than what was built here. Not attempted.

One more real, separate wrinkle surfaced and was deliberately left unsolved by design: Steam, when running, intercepts the Guide button completely independently of Windows' Game Bar — confirmed directly in Valve's own developer documentation. It has its own client-side setting ("Guide Button Focuses Steam") with no registry equivalent, and disabling one system does not disable the other. Automating Steam's own configuration was considered and deliberately not pursued — modifying another vendor's application state is a different, riskier category of thing than a single OS registry DWORD, and out of scope for what this project should be reaching into. It's documented as something to check manually instead.

**Given all of this was confirmed rather than assumed, Guide became the actual default** for a fresh Xbox controller setup — the same status the PS button has for PlayStation controllers — rather than staying opt-in. **Confirmed working end-to-end on real hardware the same day**, including through the official Xbox Wireless Adapter dongle specifically: pressing Guide reliably toggled HOTAS/Normal mode, with no Game Bar overlay appearing and no interference with the rest of the session. Both the vJoy-forwarding suppression (so a Guide press can't also fire whatever vJoy button it might otherwise be mapped to) and the toggle-detection logic were extended in parallel with the PS button's own versions of the same mechanisms, rather than as separate, divergent code paths.

### A sleeping controller made the relay read its own virtual pad (fixed in v1.0.1)

**The symptom.** Found after v1.0.0 shipped, by a real user. A wireless Xbox-style controller on its 2.4GHz dongle was left idle long enough to put itself to sleep (about 10 minutes for this one). Afterwards the relay's dashboard still said READY, but showed `Updates/sec: 0.0`, a battery reading of "wired" and stick values frozen in place. Waking the controller did nothing. The only way out was closing both the relay and the game.

**What was actually happening.** Three separate failures stacked up.
1. **The relay locked onto its own virtual pad.** Every time the real controller disconnected, v1.0.0 destroyed the virtual gamepad, then immediately scanned for a controller by taking the first XInput slot that answered. Removing a ViGEmBus virtual pad is not instant. Measured directly, its XInput slot keeps reporting "connected" for about a second after removal. So the scan found the relay's own dying pad, treated it as the real controller and created a new virtual pad. After a cycle or two it settled into reading the new virtual pad and writing the same values back into it: a stable loop with nothing to break it. A real controller waking up later got a free slot, but the relay never scanned again because it believed it was already connected.
2. **The game lost its controller.** The pad the game had been reading was destroyed and replaced by a different device, which many games don't pick back up mid-session.
3. **The real controller stopped being hidden.** On each new connection the relay re-registers the real controller with HidHide. The controller was asleep, so that failed. The failure path had been written, during an earlier fix, to un-hide *everything* rather than risk leaving the wrong device hidden. That included this session's own real controller. HidHide's hidden list was confirmed empty while the relay was still running, so the controller would have been visible to the game the moment it woke.

**Why it was missed.**
- **The code didn't match the documented design.** [Core architecture](#core-architecture) above says both virtual devices are created once and stay present for the whole session. vJoy did. The virtual gamepad was quietly created and destroyed per controller connection, and nobody re-checked the code against that invariant.
- **"First match wins" again.** The [all-night freeze](#the-all-night-freeze-a-plausible-theory-that-was-completely-wrong-and-the-real-cause-underneath-it) was this same class of bug, and the lesson was that any "take the first device that answers" enumeration is a latent bug. That got fixed in DirectInput and HidHide enumeration. The XInput scan was never audited for it.
- **The tests were too quick.** Reconnects were tested by switching the controller off and straight back on. A controller that returns within seconds gets back the lowest free XInput slot, which the scan checks first, so the relay picked it up and everything looked fine. The relay only settled into the self-loop when the controller stayed off for a while, which is exactly what an idle sleep does and a quick off/on doesn't.
- **A fix for one bug created this one.** "Un-hide everything when registration fails" was a correct fix for a real earlier problem: unrelated devices stayed hidden indefinitely. Nobody asked what that path does when the "failure" is just the session's own controller being asleep.

**The fix.**
- **The virtual gamepad now lives for the whole session**, as designed. It goes centered/neutral while no controller is connected and keeps its type across reconnects (the V key still switches it deliberately).
- **Every way the relay looks for a controller now explicitly skips its own virtual pad:**
  - DirectInput, raw HID and HidHide's candidate list check the device tree. A device with any ancestor driven by the `ViGEmBus` service is virtual; VID/PID can't tell them apart, since a real and a virtual Xbox 360 pad are both `045E:028E`.
  - XInput skips the pad's slot. That slot is found by **probing**: when the real controller drops, the relay writes two different near-zero states (values of 1–5 out of 255/32767, far inside any deadzone) to the virtual pad and sees which slot reports exactly those values.
- **The session's real controller stays hidden** through a failed re-registration. Anything else is still cleared.
- **No stuck input on disconnect:** vJoy and the virtual pad each get one centered, released frame.
- **Rumble follows the controller:** it's forwarded to whichever slot the real controller is on now, not the one it had at startup.

**A second miss, during the fix itself.** The first attempt didn't probe. It asked ViGEmClient which slot its pad was on (`vigem_target_x360_get_user_index`), whose documentation describes it as compatible with XInput's user index. Tested on a bench with only virtual pads present, it matched. On the real setup it didn't. That call reports the player number assigned by Windows' Xbox 360 driver (xusb22), which only counts 360-style devices, while XInput's slots also count Xbox One-style (GIP) controllers like the one being tested. It said slot 0, but the pad was really on slot 1. The relay skipped the wrong slot and latched onto its own pad again. The real-hardware retest caught it immediately, with the identical symptom. The probe replaced it because it asks XInput itself, the same API the scan uses. Same lesson as the [testing methodology](#testing-methodology) section, learned again: test with the real hardware mix, not a clean bench.

**Verified on real hardware** with the same controller and dongle. After an off/on cycle, the relay picked the real controller back up: the dashboard showed the controller's real battery level, not "wired". The log showed the same virtual pad kept throughout, and the real controller re-registered with HidHide on the first attempt. A separate, non-whitelisted process (what a game sees) could see only the virtual pad, not the real controller. Then the real test: the controller turned off in the middle of an actual game session and was turned back on. The game kept working with no restart of anything.

### Free look in HOTAS mode: three dead ends and what worked (v1.1.0)

**The ask.** Flying with a gamepad in HOTAS mode left no way to look around. The goal was Arma-style "hold a button to free look": hold RB, and the right stick looks around instead of flying; let go, and the view snaps back.

**Dead end 1: a joystick look axis.** The first version fed the right stick into two new virtual-joystick axes (Slider0/Slider1), bound to the game's Look Left/Right/Up/Down. In the game it was jumpy and slow, and the camera only moved while the stick was *moving*: "moves a little, gets stuck, I move it again, it moves further".
- **That led to a real bug on our side.** Measured with a raw HID reader, the virtual joystick sent **zero reports per second while the stick was held still**, and up to about **8,300 per second while moving**. The relay only wrote on input changes, and each write was 24-26 separate per-field calls, each one its own half-updated report.
- **That bug is fixed for good** (see "steadier output" below). But even with a capture-verified clean stream at 377, 1,000 and 2,000 reports per second, evenly spaced, with no gaps and no conflicting values, that game's joystick free look stayed glitchy. The relay's signal was clean, so the rest was inside the game.

**Dead end 2: look buttons instead of an axis.** Pushing the stick past halfway held a "look left" or "look right" virtual button. It was also glitchy, and too slow at the game's fixed speed.

**A limit, not a bug: that game's free look is world-locked.** The camera holds a compass heading while the aircraft turns, the same with every input device. Re-anchoring it to the aircraft would mean auto-tapping the game's reset button many times a second. That's an input macro, so it was rejected outright, the same as any other macro.

**What worked: the game's own keyboard/mouse free look.** In that game, holding Left Alt and moving the mouse gives fast, smooth free look, and it works fine alongside joystick flying. So while RB is held, the relay:
- holds Left Alt,
- turns the right stick's left/right into relative mouse movement,
- leaves up/down on pitch, because the user wanted to keep correcting while looking.

**Design details:**
- **Speed** comes from real elapsed time with sub-pixel carry, not from how often updates go out, so timing jitter can't change it.
- **A small dead zone** on this one path stops a resting stick from creeping the camera.
- **Left Alt is released on every way out:** letting go, switching modes, disconnecting, Ctrl+C, a fatal error, and the crash handler. A stuck Alt would break the whole keyboard.
- **Nothing is installed**, so there's nothing to clean up.
- It's the same kind of stick-to-mouse remap DS4Windows and Steam Input do, and it can be switched off per game (`freelook=off`).

**Two smaller decisions:**
- **Pitch/roll go to center while looking, not hold-last.** In a rate-controlled flight model, center means "keep the current attitude"; holding the last value would keep rolling the aircraft.
- **The stick flies again instantly after letting go.** A first version waited for it to come back to center first, which was rejected: if you see a rocket and already have the stick pointed to dodge, it has to work right away.

**Steadier output (kept from dead end 1, and good for everything).** Every write is now one complete `UpdateVJD()` report. The vJoy SDK's `JOYSTICK_POSITION_V2` was copied field-for-field from vJoy's real `public.h` and size-asserted, not guessed. A dedicated thread re-sends the latest report at a steady 1,000 per second, paced against absolute deadlines. A plain 1ms timer re-armed each tick only managed 678 per second.

**Also learned:** the Xbox **Share** button can't be used as a relay button. Standard Xbox controller input has no Share at all. It only exists on the controller's raw HID side, and Windows only delivers that to the app in the foreground. A background reader got zero reports even for ordinary button presses.

### Stream Deck control without touching the controller path (v1.2.0)

The goal was to show and switch the relay from a Stream Deck. The obvious route, a Stream Deck button that sends the relay's hotkey, fails exactly when it matters. The relay runs elevated, and so do many games and launchers, and Windows' UIPI blocks keystrokes from a normal-integrity app into a higher-integrity window. So the relay now optionally listens on a named pipe instead. It's built to be impossible to notice from the controller's point of view:

- **It isn't in the input loop.** The pipe has its own thread, which only parses text and records requests.
  - Mode changes are a single atomic compare-and-swap, the same variable the hotkey flips.
  - Pad-type and free-look requests are "last request wins" slots. The main loop applies them in its existing ~15 Hz dashboard step, never in the read-and-forward path.
  - Live input for display is a 12-byte copy taken in that same dashboard step, from the sample the dashboard just drew. The controller-to-game path does no extra work at all.
- **A pad switch is refused unless a controller is connected.** The relay's state flips to "waiting" the instant the connected loop ends. This keeps the v1.0.1 bug class out: a virtual pad being re-created while nothing real is attached.
- **Elevated server, unelevated clients.** The pipe gets an explicit security descriptor. SYSTEM and Administrators have full access, interactive users get read/write, and a medium mandatory-integrity label lets a normal-integrity Stream Deck connect at all. `PIPE_REJECT_REMOTE_CLIENTS` keeps it local. It has a single instance, strict line parsing, a 1-second read timeout, and backoff on errors.
- **It's off by default and absent from the `_SAFE` build.**

The Discord button followed from a real use. In Normal mode the game reads the virtual Xbox pad, and vJoy is kept silent so it never sees input twice. But Discord's keybinds can't see the Xbox pad. The first version re-enabled the pressed button's own vJoy slot in Normal mode. Review caught two problems with that:
- That slot was already bound to an in-game action, so the game would also see it.
- A Discord bind on it would fire in HOTAS mode too.

The shipped version presses a slot an Xbox controller never uses (button 18, the PlayStation touchpad's slot) and only in Normal mode. It arms only on presses that begin in Normal mode.

A 21st vJoy button was considered and rejected. Changing the device descriptor makes every switch between builds re-run the driver-configuration path on launch, a cost the default build shouldn't pay for an opt-in feature.

### Head tracking: mouse won, and what the game's reset does

(2.0 went back to the joystick. See [Off the mouse after all](#off-the-mouse-after-all).)

Head tracking was first designed around the virtual joystick: spare look axes, bound in the game, with no mouse involved. In testing the axes moved correctly at 1000 reports a second, verified with a raw HID read, but the camera didn't follow, and turning on the game's absolute joystick look broke normal free look. Mouse movement through the game's own free look worked right away, so that's what shipped. The joystick route was removed instead of being left in as an untested option.

At first the head tracker wasn't in this project: opentrack read the webcam and sent its result over UDP to localhost, and the relay was the only thing that talked to the game. It's all on its own threads, and none of them exist until head tracking is first used, so the controller path isn't touched.

Things only real play found:

- **The game's reset turned its free look off.** Tapping the game's free look reset with no Alt held made the camera stop following, while the relay was still sending. So head mode holds Left Alt the whole time the game has the mouse, and lets go of it just for the tap, the same order that already recentered normal free look. Tracking then survives a recenter.
- **A focused game isn't a game you're using.** Focus alone moved the cursor around the desktop, because a game stays focused while you use the mouse on another monitor. Logging the cursor during play showed the game hides it while flying and shows it in menus and elsewhere, which turned out to be the rule that was needed: focused, cursor over it, and cursor hidden.
- **Compiling during a test looked like a tracking bug.** One round felt clearly worse, with no change to the tracking code or its settings. That round was the one where builds were running during play. The next round, with nothing else running, was smooth again.
- **Letting go of RB shouldn't move the center.** The camera's position is only ever a running total of mouse movement, so head mode counts what the stick added during a hold and sends exactly that back when you let go.
- **Two things starting the tracker meant two trackers.** A Stream Deck plugin and the relay each checked whether opentrack was running and started it if not, so they could both start it at once. Now only the relay starts it.
- **A pause with nothing on screen eats a key press.** The setup screen waited 2.5 seconds for the camera to come free before showing anything, so people pressed `H` again, and that press then cancelled the camera menu the moment it appeared. It now shows the screen first, throws away keys pressed during the wait, and never treats `H` as an answer.
- **"Is the game focused" went by window type at first.** That worked in the game it was built on, but it would have matched every Unreal Engine game and no others. Now it's the `.exe` set in the relay. The name comes from the system's process list, so nothing opens a handle to the game.

### Keeping only the parts of opentrack that are needed

v1.3.0 shipped opentrack's full installer: a 200 MB download, a 315 MB install, and settings left in the registry and Documents. That was the opposite of how the drivers here are handled, where the zip keeps only what's needed. v1.3.1 follows the imports from the exe and the three modules in use, and keeps those 39 files: 99 MB, unmodified, from a clean install of the official release. A `portable.txt` turns on opentrack's own portable mode, so its settings stay in its folder. Testing confirmed the registry and Documents didn't change, and the only new files were the two settings files setup writes.

That still left a separate program with a window and a tray icon, and it still wasn't how the other tools are used, so it didn't last.

### Baking the tracker into the relay

v1.4.0 ports the tracker to C, inside the relay, the way the relay already loads `ViGEmClient.dll`. Only Microsoft's ONNX Runtime and the model files stay outside. The code is `src/head_tracker.c`.

**The first port was shaky, and the reason is worth keeping.** It followed opentrack's current code, but the feel had been tuned on its 2026.1.0 release, and the two differ. The newer code runs the pose network on the full-size picture. 2026.1.0 halves the picture until it's at most 640 wide, and cuts the head 5% larger. That sounds worse, but the softer picture carries less pixel noise, and the int8 model is very sensitive to it. Matching the release took frame-to-frame jitter from about 1 degree to about 0.35 on the same camera. **Port from the version that was actually tested, not the newest one.**

It was checked against the real thing by saving camera frames and running them through both the C code and a reference built on real OpenCV: the whole-picture input came within 1/255, the head crop within 2/255, and the angles showed no bias. Then it was flown.

Going through DirectShow, as the release does, also brought virtual cameras back: Media Foundation, tried first, can't see them. And the rule for the camera got simple once the relay owned it: on only while free look is head, the mode is HOTAS, and the chosen program is running.

### A fresh PC never had HidHide's tool

Found in a pre-release read of every page against the code, not by a user report. The relay ran HidHide's command-line tool from Program Files, where HidHide's full installer puts it. But the relay only installs HidHide's driver, so on a PC that got HidHide from the relay, the tool wasn't there and hiding the real controller had nothing to run. It went unnoticed for months because the development PC has the full install, and the Windows Sandbox test has no controllers to hide. The zip had carried a copy of the tool all along, unused. The relay now uses it when Program Files has none.

### HidHide was installed but never switched on (v2.0.1)

Found on 2026-12-05 on a friend's PC, with a GameSir G7 Pro on its 2.4 GHz dongle. The relay said Ready. HidHide's own settings looked right: cloak on, the right device on the list, the relay allowed. The game still got every press twice.

The cause was one level down. HidHide hides nothing until Windows loads it for a device, and Windows only does that for device classes that list it in their `UpperFilters`: `HIDClass`, `XnaComposite` and `XboxComposite`. HidHide's official installer adds those entries. Its driver package, which is all the relay installs, never does: not the `.inf`, not the driver, not the command-line tool. So every PC where the relay installed HidHide itself had a HidHide that sat in no driver stack. The development PC had the official install, which is how it went unnoticed.

Wrong turns on the way, each ruled out with evidence:
- **Windows and driver versions.** The friend's PC was updated to match the working PC, with no change.
- **HidHide 1.4 vs 1.5.** 1.5 only changed the updater.
- **HidHide's inverse mode.** It was off.
- **Deleting `dc1-controller.inf`.** That was suggested, but it's Windows' own Xbox driver, not a vendor one. It wasn't touched.

The clue that settled it was the pad's driver stack (`DEVPKEY_Device_Stack`): `hidgamepad → xinputhid → HidUsb`, with no HidHide in it.

v2.0.1 checks the three classes on every start and adds HidHide where it's missing, behind the same restore point and admin prompt as a driver install. It refuses unless `HidHide.sys` is on disk and the service is running. A class filter naming a driver Windows can't load is exactly what bricked keyboard and mouse in [the incident above](#the-critical-incident-an-uninstall-step-bricked-keyboard-and-mouse-system-wide). The uninstaller's existing cleanup already takes the entries back out.

And Ready now means it. After hiding a pad, the relay checks that `\Driver\HidHide` is in that pad's stack. If it isn't, the window says Not hidden.

### "Wired Xbox can't be hidden" was wrong (v2.0.2, v2.0.3)

The same day, a SCUF Envision Pro on its wireless dongle. The dongle presents itself as a wired Xbox 360 pad, so it runs on Windows' `xusb22` driver. That's the case [Known Limitations](KNOWN_LIMITATIONS.md#wired-xbox-and-scuf-pads-hidden-since-v203) had written off as unhideable. With HidHide actually switched on, hiding the pad's `XnaComposite` device by hand worked at once. The old test had only hidden the HID part.

v2.0.2 hid the HID node's parent too, and missed. The chain is `HID …&IG_00` → `USB …&IG_00` → `USB 045E:028E` (`XnaComposite`), so the device is the grandparent. v2.0.3 walks up to three levels, `XnaComposite` only, because Xbox One-style pads already hide through their HID node.

From v2.0.3 on, every release went to the friend's PC as a test build before it went public. **Test a hiding change on the real device before publishing.**

### Hidden, but not player 1 (v2.0.4)

With the SCUF hidden, War Dogs in Normal mode got no controller at all. Windows numbers 360-style pads in the order they connect, and a hidden pad keeps its number. The SCUF connected first, so it stayed player 1. The relay's virtual pad, also a 360 pad, became player 2, and the game only listens to player 1. A GameSir doesn't hit this: it's an Xbox One-style pad, so the virtual pad is the only 360 pad and gets player 1.

v2.0.4 re-creates the virtual pad the moment the real one drops, if it isn't on slot 0. It takes slot 0, and the real pad lines up behind it when it comes back. The window says **Replug it once so the game gets player 1** while that's needed. Creating the virtual pad first, at start, wouldn't have been enough on its own, because a pad plugged in before the relay still gets there first.

The double input that started the evening turned out to be something else again: Steam Input. Steam reads the real pad itself and hands the game its own controller, whatever HidHide hides. [Turn it off for the game](KNOWN_LIMITATIONS.md#steam-input-must-be-disabled).

## What works and what doesn't

The full, plain-English breakdown — connection type by connection type, with a "why" for each real limitation — lives in two places:

- **[Compatibility Cheat Sheet (PDF)](Controller_Compatibility_Cheat_Sheet.pdf)** — the friendly, no-jargon version.
- **[KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md)** — the technical version, for anyone extending this code.

## Credit

None of the driver-level engineering this project depends on was built here. See **[THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md)** for full credit and license text for opentrack, vJoy, HidHide, ViGEmBus, and ViGEmClient, and for the real, working reference sources (DS4Windows, the Linux kernel's HID drivers) that made the rumble/LED/battery reverse-engineering in this project possible without guessing. This project is a comparatively small piece of glue on top of a genuinely large amount of other people's driver-development work.

### Off the mouse after all

On 2026-10-27 a player reported a ban "for hacking" with only a head tracker running, "my head becomes my mouse". The game studio's CEO replied that detection had recently been dialled up, and that it sounded like inhuman mouse movement. No outcome or official rule followed that could be found, but the relay was moving the mouse the same way, constantly. So 2.0 removes every bit of it: no `SendInput`, `mouse_event`, `keybd_event` or `SetCursorPos` anywhere in the program, and no held Left Alt.

The earlier joystick try had failed for a reason nobody caught then. It bound the axes by editing the game's settings file, and that doesn't move the camera. The game's own bind screen writes the binding differently. Bound there, the same axes worked.

Mapping needed its own tool, because a bind screen only sees an axis that moves, and a head or stick moves every axis at once. `Ctrl+Alt+K` and `Ctrl+Alt+L` push one axis alone for 8 seconds. They refuse to run unless the mouse cursor is showing, so they can't fire while flying.

Axes aren't a mouse, and that showed:

- **The game's absolute look snaps to center near the middle,** probably because it reads near center as letting go. It's responsive and can't drift, so it's the default, and a center skip steps over that spot.
- **Without absolute look the axis is a turn rate,** so the relay has to measure how fast the head turns. That's smoother near center, but it lags and can drift, because nothing tells the game where center is.
- **Re-zeroing after a tracker hiccup snapped the view.** The center now moves only on a plain RB tap, the first pose and a tracker restart. A short hiccup holds the view where it is.
- **Three bind quirks:** a bind made during a sweep saved an off-center value, the game has no dead zone setting for free look, and the settings file's names change with each game build, so none of this can be hardcoded.

The mouse still feels sharper, and that was weighed honestly. It's a trade: less sharp, but no mouse movement left to look inhuman. v1.4.1 stays up for anyone who wants the other side of it.
