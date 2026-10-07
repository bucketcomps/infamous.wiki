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

Last updated: 2026-10-06 8:46 PM CDT

## 2026-10-06 8:46 PM CDT — Compiled code keeps running inside the system libraries' calls

- The fast compiled path now stays on when the game calls into the real system libraries and comes back. Before, it switched itself off at the first deep call.
- Over a 4-million-instruction stretch of the boot, about 86% now runs compiled. It matches the slow reference step for step (12 of 12 checkpoints), and runs about 3x faster.
- Checked independently by a second engine, then by the full test suite (the change, merged).
- Not claimed yet: equality beyond those 4 million instructions. That longer check is next.
- Also in the last hour: the boot now plays the whole intro movie and stops at the next missing system call right after it. The fix for that call has passed review and is queued for testing.

## 2026-10-06 8:21 PM CDT — Mixed nine-byte C reset qualified; acceptedmain remains4,074



## 2026-10-06 6:42 PM CDT — Three-word reset C qualified; acceptedcount remains4,074



## 2026-10-06 6:15 PM CDT — First full-colour frame from our own boot

- This is our own boot's frame at flip 321, in **full colour**, and it is **byte-for-byte identical to the real movie's frame** in all three colour planes, not just brightness.
- Today's earlier captures were black-and-white because our frame *saver* read one colour plane from the wrong place on alternate frames. Frames where it read the right place, like this one, are exact in full colour. The saver fix is in review; after it lands every captured frame will be in colour.

## 2026-10-06 6:10 PM CDT — Our boot plays the Sucker Punch logo

- Our own boot (not RPCS3) has played through to the **Sucker Punch logo** in the intro movie, flip 317 of the 373 the splash movie takes.
- These are brightness (black-and-white) captures. The colour bug we found today turned out to be in how we *save* frames, not in the game; that fix is in review, and full-colour captures follow once it lands.
- Every saved frame's brightness is byte-for-byte identical to the real movie: **255 of 255** this run, **655 of 655** across all runs (movie frame 313 of 353).
- Every flip is being recorded; next stop is the end of the splash movie and whatever the game shows after it.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
