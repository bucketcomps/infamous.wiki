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

Last updated: 2026-10-05, 6:13 AM CDT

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

## 2026-10-05 5:35 AM CDT — A second PS3 confirms our tables and finds 9 places RPCS3 is wrong

- **The slim (45 nm Cell) matches our model built from the fat (65 nm):** 577,616 of 577,616 estimate results bit for bit. The hardware tables we measured hold across chip revisions.
- **Nine differences between a real PS3 and RPCS3**, each with exact example inputs. Rounding modes are ignored, NaN values get rewritten, an SPU instruction isn't implemented, and more. These become fixes in our public RPCS3 fork.
- **The run took about one second** on the console, not the 20 minutes we guessed. A bigger probe (v2) is being built to cover every float and vector instruction the game uses, plus integer edge cases and per-instruction timing. It touches no saves, reads no personal data, and gets a safety review before release.
- Details: [Hardware Probe Results](Hardware-Probe-Results).

## 2026-10-05 5:12 AM CDT — Boot 5 gets further (233.8M, 4 frames), then the game keeps waiting on the movie decoder

- **The timer fix worked on the real game:** boot 5 passed the old stop at 231.7M instructions and reached **233.8M with 4 frames shown**. Its save points landed at exactly the same instruction counts as the previous boots again, so runs stay reproducible.
- **Then it stalled on the same wait:** the main thread keeps waiting on a 250 ms timer for the movie decoder (which runs on the PS3's helper chips). The most likely story is that the timeout fires, the game checks, the decoder isn't done, and it waits again. That's normal for a game, but our deadlock detector called it stuck after 35,094 rounds. The other possibility is that the decoder isn't getting enough time. We're measuring which from the save at 225.6M before changing anything.
- **More functions approved:** two more are approved on top of main's 4,070 (and two more besides), so main reaches **4,072** when the next one merges.

## 2026-10-05 4:58 AM CDT — Save points work with the fast native core; a second PS3 sends its hardware data

- **Save points now work with our native code core.** That core already runs much faster than our Python interpreter, but save points only worked in Python, so every long test boot used the slow path. A save-and-resume on the native core now ends in exactly the same state as a run that never stopped. A second engine checked it independently: every register and memory byte survives the round trip, and loading a save under the wrong engine is refused. The first full boot on it is running now. Its time to the first save point will give the real speed number.
- **A second console ran our hardware probe:** a slim **CECH-2001A**, which has the newer 45 nm Cell (our first was a fat 65 nm). In one run it recorded 2.07 million results across nine areas: vector and scalar estimates, the never-measured `vexptefp`/`vlogefp`, rounding and conversions, fused multiply-add, SPU floating point, and timing. Seven sections completed, one was partly skipped on purpose for safety, and one (console identity) is always skipped.
- **First number from it:** the main CPU runs its simple test loop at about **1,600–1,800 instructions per microsecond**. Our hardware-timed clock had assumed 1,600, so the guess was close, and now it's measured. The full comparison (45 nm vs 65 nm, vs exact math, vs RPCS3) is running.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
