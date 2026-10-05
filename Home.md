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

Last updated: 2026-10-05 12:28 PM CDT

## 2026-10-05 12:28 PM CDT — Safety review caught a black-screen bug in the extended probe; fixed build back in review

- **Extended probe RC1 rejected by our own safety review.** It quit 46 µs after asking the PS3 whether video output was on. It never drew a single frame, so the volunteer would have seen only a black screen.
- **Cause:** the open-source PS3 SDK's header says "video on" is 1, but the PS3 itself reports 0. The volunteer's real console proved it: its probe-v2 record shows `video_state = 0` while running 1080p. RPCS3's code agrees.
- **Why the tests missed it:** all 207 host tests passed, because none of them modelled that value. Only running the actual package caught it. This is why nothing goes to a volunteer without a run-through first.
- **Safety audit (on the binary) was clean:**
- no hypervisor calls; only normal system calls;
- no save, ID, account, USB or network paths;
- it writes one new file in `/dev_hdd0/tmp`;
- audio was nulled.
- **RC2 is built** with the fix (pkg `556e06dd…`) and a test that pins the value. It is back in review, and this time the run must show the confirm screen and progress frames mid-run.
- **Also in review:** the change (the lightweight condition-variable layout fix). Our float-store fix for the PS3 test suite went back for rework: its review found it flipped one proven function's result, because a NaN lost its minus sign.

## 2026-10-05 12:05 PM CDT — Our clock now runs on real PS3 timing; extended probe built, in safety review

- **the change merged** (`b7af964`, main CI green before merge). Our runtime's game clock now uses timing **measured on a real PS3** (the volunteer's CECH-2001A, probe v2) instead of guesses:
- a sleep runs 7–8 µs long and never short;
- a 250 ms timed wait ends at 250.014–250.023 ms;
- a woken thread starts 8–12 µs later (3–8 µs if it outranks the waker).
 Every number in the code cites the probe record it came from.
- **It isn't released yet.** An independent safety review is running now: an import/syscall audit, a file-path audit, and a headless emulator run. The run must show on-screen progress the whole way, because a black screen is an automatic fail. It goes to the volunteer only after that passes.
- **Next PR:** the light-weight condition variable fix (`sys_lwcond_t` layout: mutex at +0, queue id at +4, 8 bytes). It waits its turn for CI.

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

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
