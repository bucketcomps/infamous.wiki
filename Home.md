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

Last updated: 2026-10-07 1:24 AM CDT

## 2026-10-07 1:24 AM CDT — The SPU maths now matches a real PS3, checked against a volunteer's console

- The PS3's SPU co-processors handle some edge cases in floating-point maths differently from the textbook rules. Our engines now do exactly what a real console does, measured on a volunteer's PS3 slim.
- A second engine re-checked every measured case independently: **0 mismatches in 133,120 double-precision results**, plus every single-precision and conversion case.
- A boot with the new rules matches the previous boot exactly, so nothing else changed (the change, merged).

## 2026-10-07 12:23 AM CDT — Side by side: our boot vs the original movie, pixel for pixel

- On the left, the intro movie as our own boot produces it (native code, not an emulator). On the right, the original movie file, frame-synced.
- **283 of 283 captured frames are bit-identical in brightness**: zero differing pixels on the full 1280x720 picture. A second check, done separately from the tool that made the video, measured the same 283/283.
- Colour, honestly: this capture was made before tonight's colour fix, so the video shows brightness only. A full-colour run with every fix is recording now. Full video (MP4) (media omitted from public export)

## 2026-10-06 11:39 PM CDT — Four-word C reset qualified; acceptedmain remains4,074



## 2026-10-06 10:33 PM CDT — Fix for the first wall after the intro movie merged

- Right after the intro movie, the game saves a small file and sets its timestamp. Our system layer didn't support that call yet, so the boot stopped there.
- That call is now supported and merged . Two independent reviews were done by a second engine, and every test that touches it passes.
- A full boot running the new code is on its way to that point now. We'll post what the game does next once it gets there.

## 2026-10-06 10:22 PM CDT — Sparse twelve-byte C reset qualified; acceptedmain stays4,074



## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
