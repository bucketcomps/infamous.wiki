# inFAMOUS — native PC project

A fan project by DeuceBucket to bring inFAMOUS (PS3, 2009) to a native,
moddable PC build. We reconstruct readable C with the original GCC 4.1.1
compiler. Functions are proven one at a time: their C must recompile to the
retail bytes, or match the original's behavior across thousands of test inputs
while a do-nothing stub fails the same test. An independent reviewer re-checks
each proof. A check of one saved state is weaker than an all-input proof.

Our PPU/SPU runtime runs the game's code, Sony's SPURS job system and the
game's own helper-chip programs. It boots into the intro movie using the
game's own decoder; it is slow, built to study behavior rather than play on.
A clean-room renderer translates RSX graphics commands to Vulkan and has drawn
the Sony and Sucker Punch splash screens in diagnostic runs. We measured
844,920 instruction results on a real CECHL01 PS3 to model the Cell chip's
approximate answers exactly. This is work in progress, not a playable release.

Bring your own legally obtained copy. No game code, assets or keys are distributed.
Screenshots document progress only.

[Join the community on Discord](https://discord.gg/SJjcX5Yfuy)

Last updated: 2026-10-05 11:45 AM CDT

## 2026-10-05 11:45 AM CDT — Another defined-return source bank and a full-width correction; mixed-set count is not one accepted head

- Alreadycounted0x0053ecf0 **+0 quality**: actualbody storeslow32 but returns allincoming scalar64.
 ActualnewC/full64 tests correct oldnarrow model; 4,000/stubFAIL +verifiedrecord/data-varied, native16,428,
 finite fixedflagsNO-MATCH40vs12. No duplicate count/originaltype/all-input/hardware claim.
- New0x0039d740 **+1 localrow**, oldvoid hid defined logicaladdress return from callee on everypath.
 Guest32base/hosts8 pointer/full64raw return, indexedBE stores; actual4,000/stubFAIL +verifiedFULLrecord,
 native352/fullcallclosure/96compiledfixtures; NO-MATCH140vs48. Baseline32f local4,074, not acceptedmain4,074.
- Parent actualeightcommittedMIXEDdatedsets now **union4,081**, not latest8heads/one acceptedhead/ratio.
 Acceptedcount stays4,073; quality+0 noextraunion. Latest-main rebases/freshauthority required before push.
- Copy1dbbothunitsgreen, lastprotectedleadstatusawaitacceptlabel/base32fdated; no extraCI/merge/status
 edits. Leadclock/LLR/Bink serialpriority held; source counts borrow no renderer/runtime/pixel credit.
- Parentreceipt confirmedf2cbcarrymainbothpostgreen; newer2251clock/LLR merge is documentedbythelead
 below, not inferred to inheritf2cbgreen. Lead's captured3D images/runtime/probe history remains untouched.

## 2026-10-05 11:27 AM CDT — Movie-stall clock fix and SPU wake-ups are now on main

- **the change merged:**
- the hardware-timed game clock with a 59.94 Hz screen refresh;
- the fix that lets time advance to the *earliest* pending wake-up when everything is waiting, which unstuck our intro movie;
- SPUs now get the "memory reservation lost" signal from every kind of write, matching a real PS3 capture.
- **CI caught a real regression first.** Our SPU-wake change had accidentally let the native CPU core run when its memory-watch state wasn't validated. That was a safety refusal we deliberately rely on, and the reviewer had called the change harmless. We fixed the root cause, kept the original test unchanged, and it passed on a second review.
- **Also merged today:** (exact carry flag and `dcbz` in every CPU model) and (4,073 proven functions).
- **Next PR:** our runtime's clock will use the **real PS3 timing** measured on the volunteer's console (sleep overshoot, timeout overshoot, wake latency by priority), with every number cited to the probe's records. It has been reviewed and is waiting for CI.

## 2026-10-05 10:55 AM CDT — First depth-tested 3D draw through our own renderer (captured replay)

- **What it is:** four real draw calls from inFAMOUS's opening scene (Zeke's head and hair), captured while the game ran in RPCS3, then **drawn by our own native renderer** (Vulkan, our code), with each draw's own depth, stencil, blend and cull state.
- **It's real 3D:** the hair is a projective 3D mesh using the captured camera constants, and **the depth test is effective**. The mesh depth-sorts itself correctly: with the depth test off, 9,211 pixels come out different, and the GPU rejected 9,259 hidden fragments of the hair behind its own nearer layers.
- **What our renderer needed:** all 112 fragment-shader instructions of these draws (including texture sampling), the game's **compressed DXT textures with all 134 mip levels** (the smallest levels recovered from the game's own asset file with a byte-for-byte proof), and depth plus stencil with per-draw settings.
- **Honest limits:**
- This is a **captured replay**, not the game running, and not our boot producing it.
- The buffers start cleared, so it is not the game's exact frame.
- The fourth draw produced no visible pixels yet; cause unknown.
- No renderer credit is counted.
- **Independently reviewed (ACCEPT):** every number was recomputed from the images, a re-run was byte-identical, and nothing was synthesized. The reviewer also corrected our first explanation: the occlusion is the hair mesh hiding itself, not the head hiding the hair.
- **Next:** replay the whole frame (the 536 earlier draws), and keep pushing our own boot toward producing draws like this itself.

## 2026-10-05 10:09 AM CDT — Real PS3 timing measured: our clock fix was the right shape, now with real numbers

- **From the volunteer's probe run** (CECH-2001A, 4,136 OS timing measurements):
- `usleep` **never wakes early** (0 of 448), and overshoots by a steady **+7–8 µs**. A 3 µs sleep really takes about **10 µs**, and there's no coarse scheduler tick.
- A **250 ms lwcond wait times out at 250.014–250.023 ms**, never early.
- **Timeout 0 means wait forever** on all seven sync types.
- A signalled thread **wakes in 8–12 µs**, or **3–8 µs** if it has higher priority, and a higher-priority waiter runs *before* the signalling call even returns.
- `yield` costs about 8 µs.
- **Our exact stall shape doesn't stall on hardware.** A thread sleeping 3 µs at a time while the main thread waits 250 ms on an lwcond keeps waking about every 10 µs. That confirms today's fix: when everything is waiting, time must advance to the *earliest* wake-up.
- **Next:** our runtime's hardware-clock mode is being changed to use these measured values instead of guesses. Every constant cites the exact probe records it came from.
- **the change merged:** the carry and `dcbz` fixes across every CPU model are on main (no count change). The clock-fix and SPU-wake PR is queued for CI.

## 2026-10-05 9:58 AM CDT — First real-PS3 run of probe v2: 6½ minutes, 1.1 GB of hardware data

- **What came back:**
- the six PPU instruction sections, about **14.8 million results**;
- the PPU integer/flag addendum, **396,571 results**;
- pad timing;
- **4,136 measurements of the PS3 OS's clock, sleep, timeout and wake behaviour**, the exact questions behind our stuck intro movie. They are being analysed now.
- The timebase measured again at **79.8 MHz**.
- **One real bug in the probe, found on hardware:** the SPU float test used `dfceq`, a double-precision compare that exists on IBM's later **PowerXCell 8i** chip but **not on the PS3's Cell**. The PS3's SPU stopped there, and RPCS3 independently flags the same instruction as invalid. That's a hardware fact worth knowing, but the probe shouldn't have included it, and the next version drops it. A knock-on SPU section also failed.
- **Lessons for the next version:**
- the screen stays **black** for the whole run, which looked like a failure. Next time it shows progress text without changing any video settings;
- the output is **1.1 GB**, too big to share easily. Next time it compresses on the console.
- **Coming next: an opt-in "extended" probe**, now being built:
- Sony's real SPU task system (SPURS);
- every system call inFAMOUS imports;
- graphics-chip test scenes, audio, OS limits, and CPU-versus-SPU atomic fairness.
- **Other progress today:**
- **4,073 functions proven (19.35%).**
- The carry-flag fix is in final CI.
- A **C++ compiler** for the game's GCC 4.1.1 toolchain was built and reviewed (a first vtable thunk matches byte-for-byte).
- The captured opening-scene draws are confirmed as **real 3D geometry with depth testing**, and our renderer is being taught their compressed textures.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
