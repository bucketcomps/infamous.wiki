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

Last updated: 2026-10-10 2:48 AM CDT

## 2026-10-10 2:48 AM CDT — More of the game now compiles just like the original

- A batch of small functions was rewritten so they compile the same way the original game did, and a second agent re-checked each one before it counted.
- PS3 tests showed how the real console's clock behaves, and it differs from what emulators assume. Our native build will follow the real console.
- Our PS3 test tool got a fresh new look.

## 2026-10-10 2:38 AM CDT — More functions proven, and our checker now agrees with real PS3 tests

- Five more functions passed our full proof check and were re-checked independently before they counted.
- PS3 tests turned up a few places where the tool we use to check our work disagreed with the real console. It now agrees with every one of them.
- A new tool lets us ask the console questions live, which makes testing much faster.

## 2026-10-10 1:53 AM CDT — PS3 testing now runs on its own

- PS3 tests now run back to back without anyone needing to sit at the console, and the results feed straight into the project.
- A couple of tests behaved differently on a real PS3 than in an emulator. Finding exactly that is what the tests are for, and we are following both up.
- Behind the scenes we cleared space on our test server so the automated checks can run again.

## 2026-10-09 10:00 PM CDT — Comparison confirmed against the official emulator release

- We re-ran every real-PS3 test against today's official release of the main PS3 emulator. It gets the same results our earlier comparison reported: roughly half of the answers right on these graphics tests, where our improved test emulator matches the real console on all of them.
- Earlier we had used an early build of our own as the "normal emulator" baseline. That turned out not to change the totals, but the official release is now the reference we use.
- We also gave every emulator build its own cache while testing, after finding that builds were accidentally sharing one.
- 25 more functions in inFAMOUS now have names, identified by matching them against other PS3 games' code. They include some of the most-used routines in the whole game. They go through review before they count.

## 2026-10-09 8:35 PM CDT — New tests are on their way to Saber, and our recording tool is getting the real-PS3 treatment

- A fresh, smaller set of graphics tests went out to Saber tonight for his real PS3. It includes a safe redesign of the test that crashed his console last time: every risky setting is now checked against an allowed list before anything reaches the graphics chip.
- We are also pulling in the newest fixes from the main emulator project, checking each one against the real-PS3 measurements first. Anything that disagrees with real hardware stays out.
- A correction in progress: the "normal emulator" comparison we quoted earlier was run on an early build of ours rather than the official release. We are re-running it against today's official build and will update the numbers.
- Our checker can now follow two more kinds of real-PS3 vector math, and we found what blocks most of the remaining small functions from being proven: they read pointers stored inside their inputs. Work on that is under way.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
