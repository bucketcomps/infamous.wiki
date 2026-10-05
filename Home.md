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

Last updated: 2026-10-05 8:48 AM CDT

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

## 2026-10-05 8:27 AM CDT — Word store merges normally; new main4,073 is not the old copy/maxint4,073 source set

- Measured mixed-base union remains4,079, accepted store already inside (no duplicate+1). Maxint+1 could
 make4,080 only after actual counted head/set derivation, not one accepted head or percentage.
- Memory-only word store's unchanged r3 is not proof of original void/pointer return or atomicity.
 Maxint's newly defined zero-extended logical address is full64, not void; proof limits below remain.
- Source heads stay serial, zero-count tool queue last. Lead peer-recomp/installer/clock/SPU/carry/probe
 paragraphs below are preserved, not borrowed gameplay/renderer credit.

## 2026-10-05 8:26 AM CDT — 4,073 proven; what other PS3 recompilation projects teach us

- **Count: 4,073 / 21,054 functions proven (19.35%).** the change merged one more: a big-endian word store at 0x00386028. An independent re-check decoded its bytes, re-ran the proof (it passes 4,000 test cases and an empty stub fails), and confirmed exactly one row was added.
- **Other PS3 recompilation projects, studied:** Yakuza: Dead Souls, Uncharted 3, Dragon Ball Z Budokai HD and PS3Native.
- Only the Yakuza project has a real graphics-chip-to-PC-GPU path. It claims gameplay at 19–30 FPS, which we have not verified.
- The Uncharted 3 and DBZ projects draw only debug shapes so far.
- None of them runs Sony's real SPU task system (SPURS) the way we do. They replace it, and Yakuza replaces the movie player with FFmpeg.
- **The most useful lesson for our current wall:** Yakuza's runtime sends the "memory reservation lost" signal to waiting SPUs whenever the PPU writes to a reserved memory line. That's the signal our SPUs are waiting for, and a real-PS3 capture from CellGov confirms the PS3 does this. Our runtime is being checked for exactly that now.
- **Planned (not built):** a bring-your-own-game installer. It reads your own disc or PSN copy, checks its version, extracts the assets, and lifts Sony's library code from your copy, so our downloads never contain anything copyrighted. Decryption keys are never shipped.

## 2026-10-05 8:23 AM CDT — Another real C repair: maxint store and full64 defined return; canonical fixed address is limited proof

- New0x0004f490 source repair models valid32 numeric guest destination/four BE7fffffff bytes and
 **full64 zero-extended address return**, no masks; old void hypothesis omitted a defined result.
- Actual committed4,000 candidatePASS/stubFAIL +isolated verified record are **DEGENERATE one
 outcome/fixed address**, not strong/data-varied/all-input. Actual native192/64 low addresses verifies
 guards/full64 unmasked return; fixed-flags finite NO-MATCH28vs24 retained, not a global blocker.
- Local scope4,073/main4,072+1, final committed publication pending. Measured mixed-base union stays4,079;
 4,080 only prospective until counted head/set derivation, not one accepted head or ratio.
- both unit lanes green/independent accepted, but parent's last protected-status check still missed
 a standalone full40 lead marker; recheck requested, no producer approval/status/merge fabricated.
 Later source heads held and require fresh main-complete authority after normal store merge.

## 2026-10-05 8:02 AM CDT — Movie-stall fix accepted: the game's clock no longer freezes

- **Root cause:** when every thread was asleep waiting on something, our runtime refused to move the game's clock forward to the next wake-up. A real PS3 just lets time pass. So time froze at 277.77 ms, even though a sleeping thread was due to wake 2.7 µs later, and our deadlock detector tripped at 233.78M instructions.
- **Fix:** when everything is parked, time now jumps to the *earliest* pending wake-up: a sleeper, a wait timeout, an SPU timer or a screen refresh. It never jumps past one, and never while any thread can run.
- **Measured:** the corrected boot passed the old deadlock. Time keeps moving (287.63 ms reached), with 5 screen flips instead of 4, and the intro movie reached frame 3 of 353. It stopped only at the instruction cap we set for the test.
- **Independently reviewed (ACCEPT):** taking the fix out reproduces the deadlock in the new test, 123 focused tests pass, and the default (non-hardware-clock) behaviour is byte-for-byte unchanged.
- **Next wall, a lead:** at that cap, every SPU is parked waiting for a "memory reservation lost" signal on one address. On a real PS3, another core writing to that memory line sends it. A longer boot (to 600M instructions) is running now to see whether that signal ever arrives.
- **the change accepted by the lead:** one more proven function (a word store at 0x00386028). The count goes to **4,073 / 21,054 (19.35%)** once it merges.
- **New outside resources being used:** RPCS3's ps3autotests (test programs with output recorded on a real PS3, now being run through our runtime), Sony's open-source Vector Math library (checking whether the game uses it), and CellGov (another team's deterministic PS3 interpreter with real-console test captures).

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
