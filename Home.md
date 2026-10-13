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

Last updated: 2026-10-13 12:16 AM CDT

## 2026-10-13 12:16 AM CDT — Startup gets further: the game reaches its menu and story intro

- A rebuilt piece of the PS3's background job system now gets the game past its title screen, through the menu and into the opening story, in both test runs. The older path got stuck right after pressing START.
- The next stop is just after the story intro begins. We're digging into that now.

## 2026-10-12 11:05 PM CDT — Twelve more startup functions proven

- Twelve more of the game's startup functions are now proven correct against the original, with a new way of testing functions that need carefully sized inputs. Eight code updates landed today.

## 2026-10-12 6:56 PM CDT — Our renderer now draws the game's opening scene

- Our own renderer now draws Cole waking up after the blast, with the sun and shadows working, straight from our compiled build's graphics commands. Still being tuned (brightness/colour, 4K), but this is the real scene, drawn by us.

## 2026-10-12 1:57 PM CDT — Found a PS3 timing rule that likely explains a startup freeze

- The real console showed exactly how its processors signal each other. This likely explains a freeze in our compiled build's startup, and a fix is in progress.

## 2026-10-12 1:53 PM CDT — SPU math checked against the real PS3

- Pinned down exactly how the PS3's SPU computes two of its fast math estimates, matching every one of more than 160,000 hardware measurements. Our code already gets them right; we also found two small bugs in a popular emulator.
- Correction: an earlier note said our SPU math disagreed with the hardware here. That came from a measuring mistake on our side.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
