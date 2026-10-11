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
the Sony and Sucker Punch splash screens in diagnostic runs. We use
measurements from real PS3 consoles to model the Cell chip's approximate
answers exactly. This is work in progress, not a playable release.

Bring your own legally obtained copy. No game code, assets or keys are distributed.
Screenshots document progress only.

[Join the community on Discord](https://discord.gg/SJjcX5Yfuy)

Last updated: 2026-10-11 12:40 AM CDT

## 2026-10-11 12:40 AM CDT — Our own build now runs 2-4x faster

- Our decompiled build used to spend most of its time in a slow fallback interpreter. It now runs about 80% of the game's code as native compiled code, up from about 19%.
- Measured speedup: 2.2-2.4x on the standard test stretch of the boot, and about 4x on a later stretch it wasn't tuned on. The results are byte-for-byte identical to the slow, trusted path, checked independently.
- Still far from real-console speed. Next: turn the busiest routines into proven compiled code, and widen native coverage further.

## 2026-10-10 11:37 PM CDT — Evening: the test console runs graphics tests by itself, more functions staged, and some corrections

- The PS3 test app now runs graphics tests internally, with no launching. It updates itself remotely, and its first graphics result matched the earlier standalone test exactly.
- Two of the slowest, most-used routines in the game (a memory copy and a math routine) now pass proof testing. The memory copy passes within a limited size range; the math routine still has one known gap with special "not a number" inputs. Neither is counted yet.
- Speed is now the main focus: making our own build run everything natively and dropping the slow fallback interpreter from the normal path.
- Corrections: an audit of our own notes found mistakes in earlier updates.
- The renderer figure (3,285 of 3,521) counts shader programs we can handle, not drawn frames.
- The emulator speed comparison was against one of our own early builds, not official RPCS3. Measured: about 75 fps on the boot path and about 50 fps in early gameplay.
- The headline proof count on the status page is out of date and is being reconciled.
- The test console was offline for most of the day after a remote launch attempt locked it up. It is back now.

## 2026-10-10 4:07 PM CDT — Real-PS3 answers merged: renderer and CPU

- Merged: our renderer now handles 3,285 of the game's 3,521 shader programs, up from 2,056. The new ones are answered by measurements from a real PS3.
- Merged: about 114,000 real-PS3 CPU results now give the same answer in all four of our execution paths, with zero wrong answers. Cases the hardware hasn't shown us are refused, not guessed.
- New: our function-proving tool can now feed functions realistic linked data (lists, tables, nodes). Five functions that used to crash under test now pass with the correct code and fail with wrong or empty code. Not yet counted; that comes after review.
- In progress: the slow stretch after pressing Start. The helper processors were running one heavy job type the slowest possible way. We've identified it and are switching it to a faster path, and checking that the results stay identical before claiming any speedup.

## 2026-10-10 1:28 PM CDT — After pressing Start, our build isn't stuck, it's slow

- The slowdown is the console's helper processors (SPUs) running one heavy job very slowly in our build. Finding and speeding up that job is now the main task.
- Today's real-PS3 test data (about 114,000 unique CPU checks) now matches our code with zero wrong answers. Cases the hardware hasn't shown us are refused, not guessed.
- Unconfirmed: the memory comparison is a coarse measure. A second, independent check is in progress.

## 2026-10-10 12:25 PM CDT — Our CPU emulation now matches the real PS3, measured

- Our four ways of running the game's code now give the same answers as a real PS3 on every case we measured on the owner's console today. That covers rounding modes, NaN handling, vector "flush denormals to zero" behavior, and stores of tiny numbers.
- Anything the real hardware hasn't shown us is still refused rather than guessed.
- The console produced about 440,000 more answers today. They're being checked against our code now.
- A second change is waiting to merge: our renderer can now draw 3,285 of the game's 3,521 shader programs, up from 2,056, using answers measured on the real PS3.
- The test console is offline until tonight (it got stuck during a remote launch attempt; it needs a power cycle in person).

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
