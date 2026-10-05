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

Last updated: 2026-10-05 7:05 AM CDT

## 2026-10-05 7:05 AM CDT — Carry-flag bug fixed in every CPU model; probe data now public

- **XER carry fixed everywhere.** An audit found that our CPU models mishandled the carry flag on the add/subtract-with-carry and shift instructions. That covers the boot interpreter, the C interpreter, the native core and the C generator.
 In the boot interpreter, `addze` ignored the carry, so the compiler's usual signed-divide pattern (`srawi`+`addze`, 203 places in the game) could be off by one on negative numbers. `dcbz` (clear a cache line) did nothing in three of the models.
 All of them now match the Power ISA exactly. An independent reviewer rebuilt the reference from the spec and found 0 mismatches.
- **No proven function was wrong.** 3 counted functions use the carry flag. All 3 re-pass under the fixed model, and two of them actually need the correct carry to pass. No count changes.
- Whether the old divide bug changed the course of our boot runs is **unknown** until the next boot runs with the fix.
- **Bink movie trigger is now source-backed.** The controller script's "movie finished" trigger is tied to the `BinkOpen`/`BinkClose` sites decoded from the game binary. A reviewer at first rejected it on a misread address; we re-decoded the bytes, and it was accepted on re-review.
- **Probe results are public.** Raw dumps from both volunteer consoles (a fat CECHL01 and a slim CECH-2001A) are now in the public probe repo, published with the volunteers' OK.
 Probe v2 adds OS clock and wake timing, audio and vblank timing, SPU atomics and more, and is in its final build. An opt-in "extended" probe for volunteers willing to risk a crash, but never saves or IDs, is next.

## 2026-10-05 6:33 AM CDT — Actual source repair registered; copy checks refreshed on the right base

- Return/constant-store repair now has committed scope4,071 atab8c18cf, main4,070 +1. Its canonical
 evidence remains **one fixed address/outcome, DEGENERATE**; full64 result/native192 are not all-input proof.
- Parent measured **union4,078 across five committed sets**, not one accepted head or branch headline:
 comparator2/copy1/equality2/getter1/store1/repair1 are eight pending unique rows.

## 2026-10-05 6:22 AM CDT — Another actual source repair: defined return restored, but canonical evidence has one fixed address

- `0x0004f4a8` old void hypothesis hid a defined return. Actual repaired C accepts a numeric32-bit guest
 destination, writes BE `FFFFC7C0`, returns the zero-extended address at **full64 bits**; original pointer type unknown.
- Committed default4,000 candidatePASS/stubFAIL and isolated verified record are actual, but **one outcome /
 one path / body1, constant-effect/DEGENERATE**: destination fixed0x30000800. Not strong/data-varied or all-input proof.
 Separate native192/64 owned addresses check guards and full64 return without masks; still bounded.
- Main stays4,070. New +1 counted publication is pending; previous measured union4,077 remains cross-branch,
 not one accepted head; **do not call4,078 measured until the new row commits and set comparison runs**.
- Another eq7 check is VACUOUS (real and stub both pass), no count. Failed paths preserved; no global blocker.
 Source-only: lead's second-console probe, timers and movie-decoder frontier below remain unchanged.

## 2026-10-05 6:13 AM CDT — Movie stall narrowed: the game's clock stops, not a timeout loop; RPCS3 fix batch 2 passes review

- **Movie stall, first measurement (not yet independently reviewed):** replaying boot 5 from its save reproduces the wall exactly.
 The main thread gets **zero** wait timeouts and does receive the movie player's signal at 251.018 ms.
 Then guest time **freezes at 277.766 ms** while the SPU is parked, even though the movie player's next wake-up is only 2.7 µs away.
 So the leading suspect is now our idle-time advance refusing to move the clock, not starved SPUs or a lost signal. The fix is in progress.
- **RPCS3 fix batch 2 (8 files: NaN handling, XER carry, vector ops):** an independent reviewer re-ran the arithmetic and returned **ACCEPT with conditions**.
 Open conditions: one vector-sum lane fix is correct per the ISA but not yet shown on hardware, and NaN priority is ISA-text-only.
 Build and speed check before commit (the rule: never slower than stock).
- **Probe v2 is built** (15,810,888 records, about 1 GB output, writes one new file in /dev_hdd0/tmp only). Not released yet:
 the remaining coverage and a separate safety review of the source and disassembly come first.
- A host power-off at 6:05 AM stopped the running jobs. All in-progress work was saved and every job was resumed from where it stopped.

## 2026-10-05 5:50 AM CDT — Main reaches4,070; direct-main rebases fixed; seven pending source rows are not one merged count

- **More unchanged source separately banked:** equality2 plus full64 numeric getter00546688 gives child4,073;
 getter reads source+72/adds128 modulo32/zero-extends64, not a proven host-pointer return. A separate memory-only
 four-byte store00386028 is locally4,071; no original return type, GPR return or atomicity proof claimed.
- **Measured pending union4,077** is a unique address-set comparison across committed snapshots, **not one
 accepted head or a formal headline**. Seven pending rows: comparator2, copy1, equality2, getter1, store1.
 Finite tests/failing stubs do not prove all inputs or original-source uniqueness. Strict4/13 and2/2/0/0 unchanged.
- **Hardware/runtime stays separate:** the newest second-console probe results, timer fix and movie-decoder
 waiting frontier below remain intact; these source banks earn no renderer/gameplay/save/frame credit.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
