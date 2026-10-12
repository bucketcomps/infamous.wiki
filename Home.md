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

Last updated: 2026-10-12 12:51 PM CDT

## 2026-10-12 12:51 PM CDT — More graphics answers from the real PS3

- The real console answered dozens more graphics questions (stencil and half-float blending), and our renderer is being lined up with them.
- Correction: the smoke-ring fix described this morning is written but not yet in the renderer build; it's being landed now.

## 2026-10-12 12:39 PM CDT — Real-PS3 module loading: cause found

- Found why our own code modules won't load on a real PS3 running HEN: it only accepts modules signed the official way, which we don't do. We're moving our in-game hooks to a different, supported route.

## 2026-10-12 12:28 PM CDT — Progress on loading our own code modules on a real PS3

- Narrowed down why our own small code module won't load on real hardware: the console accepts modules from our app just fine, so the fix is on our side, in how the module file is built.
- The renderer's saved frames now keep their true colors when shared.

## 2026-10-12 11:31 AM CDT — Renderer now lights the scene correctly, major stability fix, interpreter accuracy improved

- Fixed a memory leak in the renderer that caused textures to stop loading after the first few seconds of the city scene. The renderer now runs the full title city with zero missing textures and zero refused draws.
- Fixed the lighting pipeline so that visual enhancements actually apply to the game's lit image instead of an unlit intermediate. The scene now looks correct under both accurate and enhanced modes.
- Decoded the game's final compositing pass and documented exactly what it does.
- Generated 4K approval stills of the title city — accurate vs. enhanced — with luminance within 1% of reference on most of the frame.
- Merged interpreter accuracy improvements: zero wrong answers across nearly 290,000 hardware-measured test cases.

## 2026-10-12 8:20 AM CDT — The smoke-ring bug is found (fix being landed)

- Found the cause of the odd rings in the game's smoke and fire: a special blend mode that emulators, and our own renderer, treated as an ordinary add. Measured on two real PS3s exactly what the console does, and fixed our renderer to match.
- One last hardware check is queued before it's final.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
