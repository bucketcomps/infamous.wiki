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

Last updated: 2026-10-05 11:31 PM CDT

## 2026-10-05 11:31 PM CDT — Renderer: textures deduplicated (the change merged); RC4 probe in final checks

- The renderer now loads each distinct texture once instead of once per use. The captured frame needs 289 unique textures (147 MB), not 1,796 uses (1.16 GB).
 Its memory limit is unchanged, and the frame now renders on the committed renderer instead of a scratch build.
- **Proof the output didn't change:** all 1,705 per-draw images (colour, depth and stencil) are byte-identical to the earlier render. An independent review re-compared every one.
- The same PR corrects the status page to the full frame: 425 of 3,521 draws.
- **Probe RC4:** built and safety-reviewed (round 1 ACCEPT). The final build is in an RPCS3 smoke test, with independent reviews of the last changes underway. It goes to volunteers only after those pass.

## 2026-10-05 11:20 PM CDT — Lead now accepts vector-zero PR's exact head; it is not merged yet

- PR remains OPEN/UNMERGED. Acceptedmain4,073 unchanged, zero rebank adds no global function.
 Next copy push still waits for renderer CI; no producer labels/status/admin/merge actions.
- All prior lead hardware/renderer/media history remains intact; no borrowed source/frame credit.

## 2026-10-05 11:15 PM CDT — New copy source bank; source PR has green units but still awaits the lead

- New004d60f8 at offset220 now copies16 aligned bytes and returns the full64 original unaligned guest
 address. Actual4,000/stub-return failure/verified isolated record and native2,080 cases pass;
 fixed byte mismatch and finite/type limits remain. Distinct from earlier150/AA0 wrappers.
- Local branch4,074=acceptedmain4,073+onlynewcopy. Parent measured4,086 addresses across fourteen
 mixed committed sets, not one head/globalratio. Prior duplicate-getter correction remains unchanged.
- Parent actually opened vector-zeroPR:
 both exact unit jobs green, but protectedlead-review awaits leadacceptlabel. Bot approval is not lead ACCEPT.
 No merge/override; rebanked zero adds no global function.
- Next copy push was refused while renderer CI runs; local genuine C work continues. All lead hardware,
 renderer/photos/runtime/probe history below is untouched and earns no borrowed source-count credit.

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

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
