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

Last updated: 2026-10-06 1:49 AM CDT

## 2026-10-06 1:49 AM CDT — Proof: what our own native boot is showing right now

- These are the actual frames our native boot has decoded so far. This is our code running the game's real Bink video decoder, **not** RPCS3. Each is stamped with its flip count and instruction count.
- From flip 26 to flip 126 it shows the Sony "presents" card with the © 2009 line. In the real game that card is supposed to sit still for a few seconds, and 100 flips is about 3 seconds of game time.
 So this looks like the card on screen in slow motion, not a crash. The longer run now under way will show whether the Sucker Punch card follows.
- Luma (brightness) only: the colour plane is captured at a timing-dependent moment and isn't reliable yet.

## 2026-10-06 1:32 AM CDT — Correction: the "intro movie freeze" is not a proven stall when measured in game time

- Our boot runs the game in deep slow motion, so we've been judging it by the wrong clock (instructions) instead of the game's own clock, frame flips.
- In the real game (RPCS3 reference) the whole intro movie, Sony card plus Sucker Punch card, lasts **373 flips** (12.5 seconds).
 In our boot the picture holds still from flip 23 to flip 135: **112 flips, well under the length of the movie.** The Sony card is meant to sit still for a few seconds.
- So the earlier "freeze at about 630M instructions" claims are **not demonstrated stalls**. They may just be the logo on screen in slow motion.
 Our runs were capped before they could reach flip 373 to check. A longer run, with logging on every movie-file read, is now under way to settle it.
- New rule for all boot reports: judge progress in flips and game seconds against the real game, and call something a stall only if it clearly outlasts the reference.

## 2026-10-06 1:21 AM CDT — SPU fix merged; the movie stall starts earlier than we thought

- The real-console SPU float rules are now in main, together with the number conversions, `mffs`, CR0, vector NaNs and `dcbz`, all from volunteer console data.
 All five of our CPU backends agree with each other. Where one can't compute the measured answer, it refuses and hands the case to the main runtime.
- Because our checker changed, every accepted function that uses those instructions will be re-graded against it. The pass and fail counts get published either way.
- **Movie stall, corrected picture:** the intro movie is one 13.5 MB file holding both the Sony and Sucker Punch cards. The real game reads it all in 207 chunks before it ends, and there's no loading screen between the movie and the title.
 In our current build the movie shows 18 frames, then holds one frame from about **240M instructions**, earlier than the 630M we reported before.
- The "stuck IO thread" turned out not to be stuck: those threads use a lock as a timer, exactly like the real game. A new instrumented boot now logs every movie-file read and thread wake-up, to tell whether the decoder runs out of data, stops decoding, or never gets woken.

## 2026-10-06 1:08 AM CDT — Renderer: 2,595 of the frame's 3,521 draws now render, including the HUD (review ACCEPT)

- The full captured frame (3,521 draws) now renders **2,595 draws** on our own Vulkan renderer: up from 425 a few hours ago, with 0 validation errors on the 3090.
- **New on screen: the HUD.** The health/energy ring, the electric power meter and the minimap render on their own layer, through the game's real shaders. They aren't composited onto the scene yet.
- Also new: 2,001 shadow-map draws now render (depth only), but nothing uses them yet, so the main scene image looks the same as before.
- What made it work: depth-only passes, surfaces of any size, alpha testing, and clears that cover only part of a buffer. Areas we don't know the contents of stay marked unknown, never assumed empty.
- An independent review re-counted the frame (2,595 / 926 / 0), checked that no draw reads an unknown area, and rendered it.
- Still missing: 926 draws, mostly shader features. They include the sky, lighting and post-processing.
 Still a captured replay from RPCS3, not our boot running the game, so it earns no credit. Clear-scissor behaviour and anisotropy are labelled unknown or approximated until the hardware probe measures them.

## 2026-10-06 12:36 AM CDT — Offset300 source PR opened; CI and independent lead review pending



## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
