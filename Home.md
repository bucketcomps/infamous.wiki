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

Last updated: 2026-10-06 10:04 AM CDT

## 2026-10-06 10:04 AM CDT — Our boot plays past the Sony card, still frame-perfect

- Our quickest boot run has moved past the long Sony card and into the next part of the intro movie, exactly on the flip the real movie says it should.
- Every frame it has saved so far is byte-for-byte identical to the real movie: **79 of 79** for this run, **243 of 243** across all runs.
- This run uses the compiled SPU engine, and moves about 2–3x more screen flips per hour than the earlier runs (44–67 vs 22–29 measured). It is at flip 141 of the 373 the splash movie takes; still far slower than real time.

## 2026-10-06 9:40 AM CDT — Renderer round 6 merged: 2,896 of 3,521 draws in the captured frame are now handled

- The renderer now handles **2,896 of the frame's 3,521 draws** (it was 2,883), including more texture formats and depth output from shaders.
- The remaining 625 are refused on purpose: those cases need a real-console measurement before we treat them as known. Our renderer won't guess.
- An independent review caught one case where we had relied on an outside reading instead of a measurement; we put that refusal back before merging.

## 2026-10-06 9:39 AM CDT — Mapped the SPU work that makes the movie slow

- We measured exactly what the PS3's SPU co-processors do while the intro movie plays, instruction by instruction, without changing the result (the measured run stays byte-identical to an unmeasured one).
- One program on one SPU does about 98% of all the SPU work. A few dozen small pieces of it cover 90% of the time.
- That gives the planned SPU-to-native compiler a short, clear first target, which is what will speed up the movie.
- A second, independent AI engine re-derived the numbers from the raw data and agreed.

## 2026-10-06 8:18 AM CDT — Proof: our own boot plays the intro movie frame-perfect

- We compared every frame our own native boot saved (not RPCS3) against the game's real intro movie, decoded separately. **147 of 147 frames are byte-for-byte identical** to the real movie's frames, in brightness.
- The timing is exact too: one movie frame per screen flip, with no skips and no repeats.
- The long "Sony card" pause we chased earlier is in the movie file itself: it holds that card for 116 frames, and our boot holds it for exactly those 116 flips. There was never a freeze.
- A second, independent AI engine re-checked this with its own comparison code and got the same answer.
- What's still slow is speed: the boot runs the movie far slower than real time. Making it faster is the main focus now.

## 2026-10-06 7:22 AM CDT — Speed groundwork: the boot can now run proven C code directly

- New, switched off by default: our own boot can hand a function to its **proven, compiled C version** instead of interpreting it, and checks the answer against the reference every time until that function is trusted.
- A deliberately wrong C version is caught and switched off automatically, and with the feature off the boot is byte-for-byte unchanged.
- Starting the feature now costs almost nothing (startup went from about 71 seconds to under 2), so it's ready for the boot's hottest functions as each one is proven.
- Measured tonight too: our compiled SPU engine runs the intro movie about **3x faster** than before, with identical results. Making the boot fast enough to play is now the main focus.
- Reviewed by a second, independent AI engine before merging (the change).

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
