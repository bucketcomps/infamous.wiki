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

Last updated: 2026-10-12 3:46 PM CDT

## 2026-10-12 3:46 PM CDT — Correction, plus housekeeping

- Correction: the 11:56 AM note said the diagnostic-module loading problem was fixed. It wasn't. The real console still refuses the module (see the 12:39 PM entry for the cause and the way around it).
- One more reviewed function landed in the main project; the proven-function count is unchanged.

## 2026-10-12 1:57 PM CDT — Found a PS3 timing rule that likely explains a startup freeze

- The real console showed exactly how its processors signal each other. This likely explains a freeze in our compiled build's startup, and a fix is in progress.

## 2026-10-12 1:53 PM CDT — SPU math checked against the real PS3

- Pinned down exactly how the PS3's SPU computes two of its fast math estimates, matching every one of more than 160,000 hardware measurements. Our code already gets them right; we also found two small bugs in a popular emulator.
- Correction: an earlier note said our SPU math disagreed with the hardware here. That came from a measuring mistake on our side.

## 2026-10-12 12:51 PM CDT — More graphics answers from the real PS3

- The real console answered dozens more graphics questions (stencil and half-float blending), and our renderer is being lined up with them.
- Correction: the smoke-ring fix described this morning is written but not yet in the renderer build; it's being landed now.

## 2026-10-12 12:39 PM CDT — Real-PS3 module loading: cause found

- Found why our own code modules won't load on a real PS3 running HEN: it only accepts modules signed the official way, which we don't do. We're moving our in-game hooks to a different, supported route.

## 2026-10-12 12:28 PM CDT — Progress on loading our own code modules on a real PS3

- Narrowed down why our own small code module won't load on real hardware: the console accepts modules from our app just fine, so the fix is on our side, in how the module file is built.
- The renderer's saved frames now keep their true colors when shared.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
