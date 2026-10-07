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

Last updated: 2026-10-07 3:00 AM CDT

## 2026-10-07 2:59 AM CDT — Checking our own work: one function sent back, one report corrected

- A math function we thought was finished (sine/cosine, about a fifth of the CPU time during the intro movie) went to a second, independent AI reviewer. The reviewer **rejected** it. It matches the game on 2,000 of 2,000 normal inputs, but we haven't proven what happens when the input is infinity. It doesn't count until that case is proven too.
- Our audit of the console test data was re-checked from scratch by a different engine. The headline count reproduced exactly: 19.7 million unique measurements. The reviewer corrected three overconfident sentences, including one where we had said another emulator got something wrong. It doesn't. The report now carries those corrections.

## 2026-10-07 2:30 AM CDT — inFAMOUS drawn at true 4K by our own renderer

- One frame of inFAMOUS, drawn by our own from-scratch renderer from the game's real draw calls, at the console's 1280x720 and again at **true 3840x2160**. It's not an upscale filter: every draw is drawn again at 4K, so fence wires, the lettering on Cole's bag, and the HUD text come out sharp.
- **3,405 of the frame's 3,521 draw calls** are drawn. 509 of those use shader rules from the published spec that are still waiting on real-PS3 confirmation; the hardware probe for that is already built.
- **Honest limit:** this is the geometry, texture and HUD pass. The game's sky, fog, lighting and post-processing aren't drawn yet, which is why the sky is black. Here it is next to what players see: ![reference comparison](images/renderer/4k-20261007/reference-vs-native-vs-4k-full.png)
- The input is draw calls captured from the game, not our own boot yet.
- The frame built one draw call at a time, in the game's own order:
- Full frames: [4K, original textures](images/renderer/4k-20261007/4k-3840x2160-original-textures-composite.png) · [4K, our 4x texture pack (AI-upscaled colour maps)](images/renderer/4k-20261007/4k-3840x2160-4x-texture-pack-composite.png) · [native 1280x720](images/renderer/4k-20261007/native-1280x720-composite.png) · [original vs 4x pack crops](images/renderer/4k-20261007/4k-original-vs-4x-textures-crops.png) · the frame built one draw call at a time (MP4) (media omitted from public export) · [X-ray: wireframe / depth / per-draw colours](images/renderer/4k-20261007/xray-2x2-normal-wireframe-depth-falsecolour.png)

## 2026-10-07 1:24 AM CDT — The SPU maths now matches a real PS3, checked against a volunteer's console

- The PS3's SPU co-processors handle some edge cases in floating-point maths differently from the textbook rules. Our engines now do exactly what a real console does, measured on a volunteer's PS3 slim.
- A second engine re-checked every measured case independently: **0 mismatches in 133,120 double-precision results**, plus every single-precision and conversion case.
- A boot with the new rules matches the previous boot exactly, so nothing else changed (the change, merged).

## 2026-10-07 12:23 AM CDT — Side by side: our boot vs the original movie, pixel for pixel

- On the left, the intro movie as our own boot produces it (native code, not an emulator). On the right, the original movie file, frame-synced.
- **283 of 283 captured frames are bit-identical in brightness**: zero differing pixels on the full 1280x720 picture. A second check, done separately from the tool that made the video, measured the same 283/283.
- Colour, honestly: this capture was made before tonight's colour fix, so the video shows brightness only. A full-colour run with every fix is recording now. Full video (MP4) (media omitted from public export)

## 2026-10-06 11:39 PM CDT — Four-word C reset qualified; acceptedmain remains4,074



## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
