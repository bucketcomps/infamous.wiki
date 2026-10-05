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

Last updated: 2026-10-05 8:02 AM CDT

## 2026-10-05 8:02 AM CDT — Movie-stall fix accepted: the game's clock no longer freezes

- **Root cause:** when every thread was asleep waiting on something, our runtime refused to move the game's clock forward to the next wake-up. A real PS3 just lets time pass. So time froze at 277.77 ms, even though a sleeping thread was due to wake 2.7 µs later, and our deadlock detector tripped at 233.78M instructions.
- **Fix:** when everything is parked, time now jumps to the *earliest* pending wake-up: a sleeper, a wait timeout, an SPU timer or a screen refresh. It never jumps past one, and never while any thread can run.
- **Measured:** the corrected boot passed the old deadlock. Time keeps moving (287.63 ms reached), with 5 screen flips instead of 4, and the intro movie reached frame 3 of 353. It stopped only at the instruction cap we set for the test.
- **Independently reviewed (ACCEPT):** taking the fix out reproduces the deadlock in the new test, 123 focused tests pass, and the default (non-hardware-clock) behaviour is byte-for-byte unchanged.
- **Next wall, a lead:** at that cap, every SPU is parked waiting for a "memory reservation lost" signal on one address. On a real PS3, another core writing to that memory line sends it. A longer boot (to 600M instructions) is running now to see whether that signal ever arrives.
- **the change accepted by the lead:** one more proven function (a word store at 0x00386028). The count goes to **4,073 / 21,054 (19.35%)** once it merges.
- **New outside resources being used:** RPCS3's ps3autotests (test programs with output recorded on a real PS3, now being run through our runtime), Sony's open-source Vector Math library (checking whether the game uses it), and CellGov (another team's deterministic PS3 interpreter with real-console test captures).

## 2026-10-05 7:32 AM CDT — Main4,072 both post-merge lanes green; actual source-set union4,079 is not one head

- Current-main copy e247/42eb now has actual committed4,000/stubFAIL +isolated verified/data-varied record,
 native5/HMC34/pins3+1 passed. Scope4,073 remains local until source serial slot/new CI/lead review.
- Parent measured **4,079 across six committed source address sets**, explicitly mixed dated bases:
 comparator685/copy626/getter37ad/oldstore/return-repairab8/count-committed alignmentf9ea.
 Not six latest new-main signatures, not an accepted4,079 head or rewritten branch numerator.
- New-main ordinary memory-only store is now remotely122d5f74/baseMAIN927 with exact CI **in progress**;
 later source pushes wait. Alignment pure-memory evidence remains **DEGENERATE one outcome**, native256
 covers all16 low4 bits/old180 mismatches but not all-input/canonical unaligned variation.
- Newly main comparator2 was already in union; no extra+2. Seven pending above currentmain4,072;
 zero-count tools aren't source progress. Strict4/13 and2/2/0/0 unchanged; carry/probe/Bink entries intact.

## 2026-10-05 7:05 AM CDT — Carry-flag bug fixed in every CPU model; probe data now public

- **XER carry fixed everywhere.** An audit found that our CPU models mishandled the carry flag on the add/subtract-with-carry and shift instructions. That covers the boot interpreter, the C interpreter, the native core and the C generator.
 On the boot interpreter's legacy path, `addze` ignored the carry, so the compiler's usual signed-divide pattern (`srawi`+`addze`, 203 places in the game) could be off by one on negative numbers. `dcbz` (clear a cache line) did nothing in three of the models.
 All of them now match the Power ISA exactly. An independent reviewer rebuilt the reference from the spec and found 0 mismatches.
- **No proven function was wrong.** 3 counted functions use the carry flag. All 3 re-pass under the fixed model, and two of them actually need the correct carry to pass. No count changes.
- **Correction (7:30 AM):** our route-2 boots were *not* affected. On main, the boot interpreter already used the exact carry whenever the libsre LLE or hardware-clock mode is on, and those boots run with it on. The inexact carry only existed on a deliberately kept legacy path. The fix now keeps that legacy path as it was and corrects the other models.
- **Bink movie trigger is now source-backed.** The controller script's "movie finished" trigger is tied to the `BinkOpen`/`BinkClose` sites decoded from the game binary. A reviewer at first rejected it on a misread address; we re-decoded the bytes, and it was accepted on re-review.
- **Probe results are public.** Raw dumps from both volunteer consoles (a fat CECHL01 and a slim CECH-2001A) are now in the public probe repo, published with the volunteers' OK.
 Probe v2 adds OS clock and wake timing, audio and vblank timing, SPU atomics and more, and is in its final build. An opt-in "extended" probe for volunteers willing to risk a crash, but never saves or IDs, is next.

## 2026-10-05 7:03 AM CDT — Main4,072 after comparator merge; more real C repair without borrowed gameplay proof

- Copy626 both fresh correct-base lanes succeeded, but new accepted CMP2 requires a fresh parent-complete
 signature-set rebase. Copy-only earlye247 has allmain2773+copy1=2774; source/low32 contract unchanged,
 parent fresh control/record pending. Current4,073 publication is local preparation, not publication approval.
- New `0x00379c48` actual C alignment fix models vector-store EA floor16: old code fails180/256 native
 cases. Actual canonical4,000/stubFAIL/isolated record remains **one outcome, constant-effect/DEGENERATE**,
 no canonical unaligned variation/all-input/type proof; memory-only no GPR-return claim.
- Measured union stays4,078, comparator2 already inside it. Alignment+1 expected4,079 only after real
 counted commit/six-set derivation, not one accepted head. Serial actual source heads first; census+0 stays local.
- Source counts don't borrow probe, frozen-clock, movie-decoder or renderer credit; lead's newest text is intact.

## 2026-10-05 6:33 AM CDT — Actual source repair registered; copy checks refreshed on the right base

- Return/constant-store repair now has committed scope4,071 atab8c18cf, main4,070 +1. Its canonical
 evidence remains **one fixed address/outcome, DEGENERATE**; full64 result/native192 are not all-input proof.
- Parent measured **union4,078 across five committed sets**, not one accepted head or branch headline:
 comparator2/copy1/equality2/getter1/store1/repair1 are eight pending unique rows.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
