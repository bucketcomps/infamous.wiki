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

Last updated: 2026-10-05, 4:58 AM CDT

## 2026-10-05 4:58 AM CDT — Save points work with the fast native core; a second PS3 sends its hardware data

- **Save points now work with our native code core.** That core already runs much faster than our Python interpreter, but save points only worked in Python, so every long test boot used the slow path. A save-and-resume on the native core now ends in exactly the same state as a run that never stopped. A second engine checked it independently: every register and memory byte survives the round trip, and loading a save under the wrong engine is refused. The first full boot on it is running now. Its time to the first save point will give the real speed number.
- **A second console ran our hardware probe:** a slim **CECH-2001A**, which has the newer 45 nm Cell (our first was a fat 65 nm). In one run it recorded 2.07 million results across nine areas: vector and scalar estimates, the never-measured `vexptefp`/`vlogefp`, rounding and conversions, fused multiply-add, SPU floating point, and timing. Seven sections completed, one was partly skipped on purpose for safety, and one (console identity) is always skipped.
- **First number from it:** the main CPU runs its simple test loop at about **1,600–1,800 instructions per microsecond**. Our hardware-timed clock had assumed 1,600, so the guess was close, and now it's measured. The full comparison (45 nm vs 65 nm, vs exact math, vs RPCS3) is running.

## 2026-10-05 4:49 AM CDT — The interpreter speed-up is real but smaller on the actual game: 1.15–1.2×

- **Measured on a real save point:** the new direct path runs **1.15–1.2× faster** on the game, not the 2.19× a synthetic test showed. We ran old and new side by side three times on the same 5-million-instruction stretch. The game's state came out **byte-for-byte identical** in all six runs, across 15 separate parts of it. A second engine reviewed the code and found no way to make it skip a measurement that's switched on.
- **Why less than promised:** this stretch is the game waiting in a tight loop for the video decoder, and that part of the code doesn't benefit as much. The machine was also busy with several test boots at once, which slows every run.
- **The bigger lever is next:** save points now work with our native code core, which ran about 8× faster than Python in earlier sampling. A full boot on it is running now. That's the number that matters, and we'll post it when it reaches its first save point.

## 2026-10-05 4:27 AM CDT — 4,070 functions proven; a 2× faster interpreter is being verified

- **Main is at 4,070 of 21,054 (19.33%).** The newest one is a bit-packing helper that returns a full 64-bit value. A second engine decoded all 14 of its instructions, then checked a model of them against our C code on 200,000 random inputs, and they matched every time. Two more are approved and queued behind it, which would make 4,072.
- **Speed:** we measured where the time goes. About 63% of our interpreter's time was spent in our own measuring layers wrapped around every instruction, not running the game. A new direct path skips those layers when nothing is measuring and keeps everything save points depend on. In a synthetic test it runs **2.19× faster**. Now we're checking it on a real save point, where the game's state has to come out byte-for-byte identical.
- **Bigger speedup in progress:** our native code core already runs much faster than Python, but save points didn't work with it, so every long test boot used the slow path. Making save points work with the native core is being built now.

## 2026-10-05 3:50 AM CDT — Timer stall fixed and verified; scripted button presses for unattended boots

- **The timer stall wasn't a real deadlock.** The game was waiting on a 250 ms timer while one of the helper chips kept working. Our deadlock detector counted that real progress as "stuck" and gave up too early. Fixed for every kind of timed wait we support. A second engine checked that real deadlocks are still caught, and that a 250 ms timeout fires at exactly 250 ms, not a tick early or late.
- **Boot 5 is running with that fix** to prove it on the real game past the old stopping point (231.7M instructions).
- **Scripted button presses.** Controller, keyboard and mouse support has existed since Oct 1 (modelled on RPCS3's pad, keyboard and mouse code, PRs and ). What's new is an opt-in script that feeds the existing controller queue on a schedule, so an unattended boot can press START + X the way a player would. On a test boot the game read the controller every frame (about 1,087 reads by 468M instructions) and saw the scripted presses 344 times. Whether that skips the intro movie is being checked now.

## 2026-10-05 3:45 AM CDT — More source banks land; independent pending branches are not one merged count

- **Separate packing/equality source banks are pending:** unchanged packing code preserves its full
 64-bit return; two equality helpers are reviewed only for low32 return bits. Their committed tests
 pass4,000 and fail same-signature stubs, with parent isolated verified/PASS records, not all-input proof.
 Rebased packing branch is **4,070**, its equality child **4,072**; these are distinct pending source sets.
- **The leading copy/comparator publication is still integrating:** its latest committed interim count
 is **4,071**, while the copy row is working publication and earlier complete staged **4,072** is dated history.
 Latest measured committed cross-branch union is **4,074**; **4,075 is expected only after the copy-row
 count commit and another set comparison**, not a single accepted head or formal headline.
- **No renderer progress is borrowed from source counts.** Strict **4/13 and 2/2/0/0**, `screenshot: null`.
 The lead's hardware-clock/vblank, save and public-probe context below remains intact.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
