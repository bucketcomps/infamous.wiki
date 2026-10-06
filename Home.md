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

Last updated: 2026-10-06 4:32 AM CDT

## 2026-10-06 4:32 AM CDT — Captured frame: 2,883 of 3,521 draws now render (up from 2,595)

- Our renderer replays one frame captured from the real game (from RPCS3, not from our own boot yet). It now draws **2,883 of the frame's 3,521 draw calls**, up from 2,595. The other 638 still refuse, and we count them openly rather than guess.
- New this round: more surface layouts, another texture format, more shader instructions and more kinds of geometry.
- An independent reviewer on a different AI engine re-counted the numbers itself and re-ran the render with zero errors before we accepted it (the change).
- This is a replay of a captured frame. It earns no progress credit until our own boot produces the frame.
- Also tonight: the project's review process got stricter (the change), and the boots keep playing uncapped, recording every frame.

## 2026-10-06 3:36 AM CDT — The intro movie is NOT frozen: our native boot plays past the Sony card

- **Proof, measured in game time:** our own native boot (not RPCS3) plays the intro movie, holds the still Sony "presents" card from flip 23 to flip 138 (116 flips, about 3.9 seconds of game time, which is normal for a logo), then **starts changing frames again at flip 139**.
 It has shown 33 different frames so far and is still going.
- So the "intro movie freeze" we chased was the Sony logo sitting on screen while our boot runs in deep slow motion. Earlier runs were stopped before the next part could play.
 Nothing in the reports was wrong about what the frames showed; we were wrong about what they meant.
- The frame at flip 146 (below) is bright, almost white. It could be the Sucker Punch card fading in, or something else. The next saved frames will tell, and we're also watching for any loop back to the start.
- **Speed is now the wall.** In the decode-heavy part of the movie our boot manages only about 6 flips per real hour, roughly 0.2 seconds of game time per hour. The movie is decoded on the SPUs and our SPU engine is slow, so a new run now uses our compiled SPU engine, which is proven bit-identical to the reference one.
- Every boot now records its frames and is tracked in flips and real time against the real game. All runs play with no caps.
- Also merged tonight: the test fix for local checks, and the design for running proven C inside the boot (ADR 0011).

## 2026-10-06 3:35 AM CDT — New sentinel-store C bank; final publication review still underway



## 2026-10-06 2:22 AM CDT — New sequential64-byte C copy banked; accepted count stays4,074



## 2026-10-06 1:49 AM CDT — Proof: what our own native boot is showing right now

- These are the actual frames our native boot has decoded so far. This is our code running the game's real Bink video decoder, **not** RPCS3. Each is stamped with its flip count and instruction count.
- From flip 26 to flip 126 it shows the Sony "presents" card with the © 2009 line. In the real game that card is supposed to sit still for a few seconds, and 100 flips is about 3 seconds of game time.
 So this looks like the card on screen in slow motion, not a crash. The longer run now under way will show whether the Sucker Punch card follows.
- Luma (brightness) only: the colour plane is captured at a timing-dependent moment and isn't reliable yet.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
