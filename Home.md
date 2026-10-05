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

Last updated: 2026-10-05 9:28 AM CDT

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

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
