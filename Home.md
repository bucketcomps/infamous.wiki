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

Last updated: 2026-10-11 12:19 PM CDT

## 2026-10-11 12:19 PM CDT — Another clean batch of hardware answers, a second game, and a teaser in the works

- A fresh batch of thousands of real-console answers came back, and our maths rules predicted every one we had a rule for. The few we couldn't predict yet are listed honestly as unknowns.
- The console is working through a new set of graphics tests. Early results answer how the GPU stores half-precision numbers.
- We've started checking how much of our toolkit already works for a second PS3 title.
- Our renderer is getting a high-end lighting mode, and a short teaser is being rendered.

## 2026-10-11 7:28 AM CDT — Faster core merged, more real-hardware answers, better tools

- Our core's speed-up is now in the main build: most of the work runs as native code, with identical results.
- The test console answered roughly 100,000 more new questions this morning. A rule we worked out earlier correctly predicted a whole fresh batch of hardware results we hadn't used to build it.
- Our accuracy-focused emulator branch now matches the real console on more of our tests; one crash it introduced is being fixed.
- Behind the scenes: better tools for running tests on the console and an organised database of everything we've measured.

## 2026-10-11 5:17 AM CDT — A new hardware fact about how the PS3 does maths

- We measured how the PS3 rounds one family of combined multiply-and-add operations, on a real console. The answer was unambiguous, and it shows a small but real difference from how existing emulation and recompilation handle it. Fixes are in progress.

## 2026-10-11 3:15 AM CDT — Overnight: a new batch of real-PS3 answers, a faster core, better tooling

- The test console ran two new sets of hardware measurements tonight: about 2,300 for one of the game's slow maths routines and a 46,000-measurement batch on questions nobody had measured before. Every batch is now checked against everything already measured, so the console only spends time on new questions.
- Our own build's core got faster again: about 92% of the work now runs as native code, with results identical to the slow reference path. Independent review accepted it.
- One graphics test that kept failing on the console turned out to be a mistake in our test, not the hardware. It is fixed for the next probe update.
- New tooling in progress: the probe becomes a tool our agent can call directly, all real-PS3 measurements go into one organised private database, and a safer remote-control layer for the console is being built.

## 2026-10-11 12:40 AM CDT — Our own build now runs 2-4x faster

- Our decompiled build used to spend most of its time in a slow fallback interpreter. It now runs about 80% of the game's code as native compiled code, up from about 19%.
- Measured speedup: 2.2-2.4x on the standard test stretch of the boot, and about 4x on a later stretch it wasn't tuned on. The results are byte-for-byte identical to the slow, trusted path, checked independently.
- Still far from real-console speed. Next: turn the busiest routines into proven compiled code, and widen native coverage further.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
