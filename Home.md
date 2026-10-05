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

Last updated: 2026-10-05 10:09 AM CDT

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

## 2026-10-05 9:28 AM CDT — Copy-only PR pushed on current main; fresh CI and independent review pending

- Remote **1db72ece0a9301074486af0d1723ff85b2a9f4df**, actual baseMAIN32f verified.
 Owned scope4,074=acceptedmain4,073+copy1, not accepted4,074. Allparent full ABI/rows retained.
- New actualpull_request37324761187 binds exactHEAD1db/base32f, unitCI **in progress**;
 fresh full40 independentlead recheck5996495395, not prior626 approval reused. No merge/labels/status changed.
- Actual sourcebank/control/isolated record and native5/HMC36/gates pass. Numericguest32 destination,
 hostsrc, low32 result only; canonicalNULLalias unobserved, finite evidence not all-input/type/byteMatch proof.
- Acceptedmain4,073 postgreen; actualmixedseven-set union4,080 separately qualified, not one head/ratio.
 Next source push held until this exact head passes serial gates; zero-count tool queue last.

## 2026-10-05 8:57 AM CDT — Render-first route resumed: four captured inFAMOUS draws are all depth-tested

- **What this is:** a renderer test, not the game running. We captured real graphics commands from the opening scene while the game ran in RPCS3, and we are now feeding them to our own renderer. It proves our renderer draws inFAMOUS's real commands correctly. Our own boot producing those commands is a separate, later milestone.
- **What the capture shows** (read from the game's own register state at each draw):
- all four captured draws have the **depth test on** (less-or-equal), with a real 24-bit depth buffer bound at 1280×720;
- three of them write depth, and the fourth is a see-through (alpha-blended) pass.
- **Reviewed:** the capture tool's draw-state export was independently checked. It is off by default and changes nothing when off. Each draw's state is copied at the moment of that draw, never borrowed from another.
- **Next:** our native renderer is drawing those four with depth testing, plus a control run with depth testing switched off, to prove the depth test really changes the picture.
- **Boot:** a longer boot run with today's clock and SPU-wake fixes is underway. An earlier attempt was lost because we edited its files mid-run, and the safety check correctly refused to save.

## 2026-10-05 8:48 AM CDT — Main4,073 both post-merge green; measured union4,080 is seven mixed-base source sets, not one head

- Current-main copydf307d/0797 now actually banked4,000/stubFAIL +isolated verified/data-varied record,
 exactmain2774+copy1; scoped4,074/new remote review remains held, no oldhead approval reuse.
- Parent measured **4,080 unique registered addresses across seven committed source snapshots**
 (store122/copyf5/getter37ad/returnab8/alignmentc2/equalitye638/maxint3e5156), explicitly mixed927/f4 bases.
 Actual max counted commit/set derivation supersedes old “prospective4,080”; not latest-main seven heads,
 an accepted4,080 head/global ratio or extra+1 for the already-unioned accepted store.
- Current-main maxint's full64 guestlogicaladdress return/stub-ret+memory failure/isolated record is
 **DEGENERATE one fixed address/outcome**, notBOOL/UINT narrowing, strong or address-varied proof.
 Native192/oldvoidmemory-only passes/fixedflagNO-MATCH28vs24 remain bounded, no type/hardware proof.
- Source bank refresh isn't new-code double credit; later heads stay serial, zero-count queue last.
 Lead's peer-recomp/installer/clock/SPU/probe/carry text below remains untouched; no source-borrowed frames.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
