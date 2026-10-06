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

Last updated: 2026-10-06 12:13 PM CDT

## 2026-10-06 12:13 PM CDT — Correction: the movie's brightness is exact, its colour is not yet

- Today's "frame-perfect" results compared only the **brightness** (black-and-white) part of each movie frame. That part is still exact on every saved frame.
- We have now checked the **colour** too. Colour matches the real movie on only **83 of 362** saved frames. On the others, one of the two colour channels is wrong: in the first part of the movie it is wrong on every other frame, and it stays wrong on many frames later on.
- We don't know the cause yet. It may be in the game's movie output or in how we save the frames. It's filed as a bug and being traced.
- The earlier entries today now say "brightness" where they said "identical".

## 2026-10-06 11:49 AM CDT — Our boot reaches the Sucker Punch part of the intro

- Every frame's brightness (black-and-white) picture is byte-for-byte identical to the real movie: **123 of 123** this run, **351 of 351** across all runs. *(Corrected: colour does not match yet, see the correction above.)* It is at movie frame 181 of 353.
- It's still much slower than real time; speeding that up is the main work now.

## 2026-10-06 10:14 AM CDT — Our boot plays on past the Sony card, every frame recorded

- Our boot moved past the Sony card into **"Sony Computer Entertainment presents"**, on exactly the flip the real movie file says the card ends. This run recorded every flip of it. (*Corrected: an earlier run today, base-02, had already passed the card, reaching movie frame 142 with sparse snapshots; this run is now the furthest at frame 145.*)
- Every frame's brightness picture is byte-for-byte identical to the real movie: **87 of 87** this run, **260 of 260** across all runs. *(Brightness only; colour is wrong on most frames, see the correction above.)*
- This is our own boot running the game code, not RPCS3. It is still much slower than real time; the Sucker Punch logo comes next.

## 2026-10-06 10:12 AM CDT — Whole-game native code: 99% of a test stretch runs compiled

- We compiled native code for every function in the game's census at once, not just the ones a test run touched first.
- On a 5.6-million-instruction test stretch of the boot, **98.95% of instructions ran as compiled code**, about 11x faster, and the result matched the slow reference at **all 116 of 116** comparison points.
- Longer stretches still stop at a known spot where the compiled code and the system-library layer don't hand back to each other correctly. That's being fixed now.

## 2026-10-06 10:04 AM CDT — Our boot plays past the Sony card (brightness frame-perfect)

- Our quickest boot run has moved past the long Sony card and into the next part of the intro movie, exactly on the flip the real movie says it should.
- Every frame's brightness picture it has saved so far is byte-for-byte identical to the real movie: **79 of 79** for this run, **243 of 243** across all runs. *(Brightness only; see the correction above.)*
- This run uses the compiled SPU engine, and moves about 2–3x more screen flips per hour than the earlier runs (44–67 vs 22–29 measured). It is at flip 141 of the 373 the splash movie takes; still far slower than real time.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
