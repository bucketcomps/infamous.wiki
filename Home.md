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

Last updated: 2026-10-05 11:03 PM CDT

## 2026-10-05 11:03 PM CDT — SPU float maths fixed to match the real console (review ACCEPT)

- The SPU is the Cell co-processor that decodes the game's Bink movies. Our SPU interpreter was doing standard PC float maths, and the real chip doesn't:
 it has no infinity, treats the top exponent as an extra-large number, always rounds toward zero and clamps instead of overflowing.
- Measured against a volunteer console's captures (wrong answers before, then after the fix): add 656→0, multiply 1,103→0, subtract 730→0 (of 2,048 each), fused multiply-add family ~1,700–1,800→0, interpolate 21,378→0 (of 26,624).
- Both of our SPU engines, the Python one and the fast C one, now agree bit-for-bit across 92,160 hardware cases plus 280,000 random ones.
- Ten other questions the probe had already answered (number conversions, `mffs`, `dcbz` size, vector NaNs) are folded in, but only for inputs the hardware actually measured. Everything else still refuses.
- An independent reviewer re-derived every count from the raw console data. It rejected the first round because the C engine was still wrong, then accepted the fix.
- Next: boot with the corrected SPU to see whether the intro movie gets past its freeze. Untested so far; this is one console's samples, not all-input proof.

## 2026-10-05 10:50 PM CDT — Correction: the frame has 3,521 draws, not 536 (419/536 was the first 536 only)

- **We overstated the denominator.** "419 of 536 draws" counted only the first 536 draws of the captured frame. The full frame has **3,521 draws**, and **425 of them (12.1%) are supported** today.
 The 419/536 figure itself reproduces exactly, but it describes a prefix, not the frame.
- Most of the unsupported draws have **no colour target**: depth-only and shadow passes our renderer does not handle yet.
 That is plain renderer work with no hardware question attached, and it is the next renderer unit.
- **First menu frames captured (RPCS3, headless):** the title screen (10,219 draws, 1,421 supported, 13.9%) and the pause menu (13,494 draws, 1,161 supported, 8.6%).
 They need almost nothing the gameplay frame doesn't. The one menu-only fix is a vertex-constant rule blocking 231 title draws.
- With no save, START on the title goes straight to the opening cutscene, so a Continue/New Game menu was not reached: UNKNOWN until a save exists.
- These counts come from one worker's census, re-derived three times by the tool itself. An independent review is pending.
 The earlier pictures are unchanged; only the fraction they represent was wrong.

## 2026-10-05 10:28 PM CDT — New vector-copy C bank; changed main and busy CI correctly prevent a source push

- New004d5e78 snapshots an aligned16-byte block at source+150 and returns the full64 original unaligned
 guest address. Actual4,000/stub-return failure/verified record and native2,080 checks pass;
 fixed-flags byte mismatch/finite-test limits retained. Distinct from earlier004d5268 at+AA0.
- Main changed9bfb→48ec before push; fresh-root copy and vector-zero banks now each count local4,074
 with different added rows. Accepted count remains4,073; zero rebank adds no global function.
- Parent measured4,085 addresses across thirteen mixed committed sets: onlynewcopy beyond4,084,
 not one head/globalratio. Earlier getter-duplicate correction and all old evidence remain intact.
- Root/CI guards refused before any source push or PR; CI still running. Fresh unchanged-main and
 empty-CI checks required, while independent C work continues. No approval/result invented.
- All lead renderer/photos/runtime/probe history below is untouched; no pixel/hardware credit borrowed.

## 2026-10-05 9:56 PM CDT — Renderer follow-up merged: 419/536 draws on main

- The texture mip-tail recovery and the anisotropy, vertex-op and EX2 work are now on main, with both CI runners green and the independent review ACCEPT.
- Filed: the committed renderer must deduplicate textures before it can render the full 419-draw frame without a scratch build.
- Filed: one old test fails only on this workstation, which blocks local pre-push checks. It does not affect GitHub CI.

## 2026-10-05 9:46 PM CDT — Another real C copy repair banked locally; source PR waits for a free CI slot

- New004d5268 copies an aligned16-byte block and returns the **full64 original unaligned guest address**.
 Actual4,000-case control/stub-return failure/verified isolated record and native1,056 cases pass;
 fixed-flags byte mismatch and finite/type limits remain, no hardware/all-input claim.
- Local5dbf branch4,074=acceptedcurrentmain4,073+onlycopy. Current-root vector-zero was freshly checked
 too but adds zero global functions. Same4,074 numerators are different source sets, not one4,075 head.
- Parent measured4,084 addresses across twelve mixed committed sets: onlynewcopy beyond4,083,
 not an acceptedhead/globalratio. Getter-duplicate correction and all older evidence below retained.
- Serial source release is now explicit, but an actual renderer CI run is in progress: no competing source
 push/PR yet; fresh all-CI-empty check required. Independent genuine C work continues meanwhile.
- All lead renderer/photos/probe/runtime history is untouched; source banks borrow no pixel/gameplay credit.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
