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

Last updated: 2026-10-10 2:38 AM CDT

## 2026-10-10 2:38 AM CDT — Five more functions proven, and our checker now matches real hardware

- Five more game functions passed our full proof check and are now recorded as verified, each one re-checked independently before it counted.
- Our proof checker runs the game's original code to compare against. We measured it against a real PlayStation 3 and found a few instruction families where it was wrong. It now agrees with the real console on every one of more than 31,000 hardware measurements.
- A new on-console tool now runs on a real PS3 and answers questions about the hardware in a fraction of a second. Its first answers are already being used to check our work.
- Another helper matched 25 small functions byte-for-byte against the original game code; those go through review next.

## 2026-10-10 1:53 AM CDT — Real-PS3 testing now runs overnight without anyone at the console

- Our small hardware tests now run on a real PlayStation 3 by themselves: each test is installed, started, read back and checked without anyone touching the console. Seven test programs ran overnight this way, and their results are checked against their own built-in fingerprints.
- The results already cover screen timing on real hardware, which matters for getting the game's picture flow right in our native build.
- Two of the tests behaved differently on the real console than they do in the emulator. That is exactly the kind of difference these tests exist to find, and both are now being followed up.
- A second helper has started writing original-style code for small functions, and its very first attempt compiled to the exact same bytes as the original game. More are in progress.
- Behind the scenes we cleared about 80 GB on our test server, so the automated checks can run again.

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

## 2026-10-09 6:37 PM CDT — Another function ready for review, and a clearer map of what blocks the rest

- One more piece of the game's code now passes our full proving check and has been independently re-checked. It goes to our banking reviewer next, who runs the check again before it counts.
- We tried 79 more small pieces of code that already had approved descriptions of their inputs. Most of them stop at the same known gap: the checker does not yet set up the memory those functions read through pointers. Knowing that tells us where the next big gain is.
- Our checker can now handle two special vector math instructions using numbers measured on a real PS3, instead of refusing them. Two independent reviewers found and fixed a hidden mistake in the first version before it was saved.
- The count of proven functions has not changed yet. Nothing is counted until the banking reviewer confirms it.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
