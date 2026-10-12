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

Last updated: 2026-10-12 11:56 AM CDT

## 2026-10-12 11:56 AM CDT — Hardware probe module fix, emulator accuracy improvements, video remaster underway

- Fixed a compatibility issue that prevented our diagnostic module from loading on the real PS3 hardware. The root cause was an incorrect authority flag in the module's container format. The module now uses the correct format and passes build-time verification.
- Consumed new hardware measurements into the private emulator and port builds: corrected blend equation handling, memory allocation alignment, and documented divergences in floating-point estimate instructions.
- Started the full video remaster pipeline: all 147 game cutscenes are being upscaled to 4K with AI enhancement and cleaned audio.

## 2026-10-12 11:31 AM CDT — Renderer now lights the scene correctly, major stability fix, interpreter accuracy improved

- Fixed a memory leak in the renderer that caused textures to stop loading after the first few seconds of the city scene. The renderer now runs the full title city with zero missing textures and zero refused draws.
- Fixed the lighting pipeline so that visual enhancements actually apply to the game's lit image instead of an unlit intermediate. The scene now looks correct under both accurate and enhanced modes.
- Decoded the game's final compositing pass and documented exactly what it does.
- Generated 4K approval stills of the title city — accurate vs. enhanced — with luminance within 1% of reference on most of the frame.
- Merged interpreter accuracy improvements: zero wrong answers across nearly 290,000 hardware-measured test cases.

## 2026-10-12 8:20 AM CDT — The smoke-ring bug is found and fixed

- Found the cause of the odd rings in the game's smoke and fire: a special blend mode that emulators, and our own renderer, treated as an ordinary add. Measured on two real PS3s exactly what the console does, and fixed our renderer to match.
- One last hardware check is queued before it's final.

## 2026-10-12 5:52 AM CDT — Big night on the real PS3: the smoke bug found, many more hardware answers, and the live render reaches the game world

- Measured exactly how the PS3 blends its smoke and fire particles. Other emulators and our renderer get this one blend mode wrong, which explains the odd rings in the smoke. The fix is underway.
- About 95 more graphics and SPU answers came back from the real console, plus timing data for the clock, screen refresh and GPU sync.
- Found two hardware limits worth knowing about, and recorded them as data instead of guessing.
- The probe can now update itself over the network and take its own screenshots safely.
- Our live renderer now runs the game into its first 3D scene at 4K, after fixing several memory and speed problems.

## 2026-10-12 12:33 AM CDT — More answers from the real PS3, interpreter fixes, and a rendering bug found

- Measured another graphics rule on the real console, which tells our renderer exactly when the PS3 throws away a pixel.
- Our CPU interpreter now matches every one of almost 290,000 real-console test results it can model; anything it can't model yet, it refuses instead of guessing.
- Traced the "chunky smoke" difference between our renders and a real PS3: most of it comes from our own texture upgrade, and a smaller part is still being investigated.
- Hardware measurement data now lives in its own private area.
- Built a pixel-history tool so any pixel on screen can be traced back to what drew it.

## 2026-10-11 5:38 PM CDT — Our renderer now draws the running game live

- The compiled version of the game now draws through our own renderer in real time on a PC graphics card, at 4K, with no PS3 involved.
- Drawing is extremely fast. The next speed work is in the game code itself.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
