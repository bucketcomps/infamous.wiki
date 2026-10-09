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

Last updated: 2026-10-09 7:07 AM CDT

## 2026-10-09 7:07 AM CDT — Our emulator fixes hold up on tests they were never tuned on

- All of Saber's second batch is now analysed. Simple rules explain every one of the nearly 2,900 measurements, and the tests he ran more than once gave identical answers every time.
- The real check: our private test emulator was fixed using only Saber's first batch. On this new batch it gets about 92% of answers exactly right, against about 49% for the standard emulator. So the fixes describe how the hardware really works, not just the first set of answers.
- The remaining misses point at four specific graphics behaviours: small compressed cube-map levels, shadow-map filtering, a start-up register value, and filtered texture precision. They are next on the list.
- On the decompilation itself: 50 more of our proven functions are now wired into the native test build in a safe side-by-side check mode. Three more functions passed thousands of automatic tests and are being independently reviewed.

## 2026-10-09 6:12 AM CDT — Saber's second batch of real-PS3 tests is in

- Saber ran our second batch of small graphics tests on his real PS3: 15 result files, nearly 15,000 measurements, all intact. Two tests were run twice and gave identical answers both times, so the console's behaviour is consistent.
- One test crashed his console and is withdrawn. It asked the graphics chip for a texture setting the chip doesn't allow. The emulator we test with quietly accepts that setting, so the problem only showed up on real hardware. We've found the cause, and future tests will check for illegal settings before they reach the chip.
- Thank you to Saber for running these and for reporting the crash right away.
- Next: scoring our private test emulator against these new results. These are measurements it was never tuned on.

## 2026-10-09 4:35 AM CDT — Other PS3 games are starting to name parts of inFAMOUS

- We dug through debug and prototype builds of several other PS3 games and demos. Some still carried their full lists of function names, and a few even carried their developers' own maps of the program.
- All of those names now sit in our private PS3 code library: several hundred thousand functions from many games, each labelled with where it came from and what kind of code it is.
- Because many PS3 games share the same Sony and middleware code, we can recognise identical pieces of inFAMOUS this way. The first 25 inFAMOUS functions found like this passed an independent check. They include standard C library routines, Sony controller and file code, an MP3 decoder and video-playback code. They are being added to the project's name list now.
- Along the way we fixed our own unpacking tool, which had been silently dropping exactly the name data we were looking for. An independent review caught it.
- Every set of labels went through several rounds of independent review before it was accepted.

## 2026-10-09 1:08 AM CDT — Our test emulator now matches a real PS3 on every answer in Saber's first test batch

- Saber's first batch of real-PS3 graphics tests had 356 answers to check. Our private test emulator now gets all 356 exactly right. At the start of the night the standard emulator got 213.
- The last fix came from tracing every draw step by step. The graphics math was right all along, but some results were never copied back to where the game reads them.
- An independent review accepted the fix, and it passed our tests on two different kinds of graphics hardware.
- More tests from Saber are lined up next. A perfect score on one batch does not mean everything is perfect.
- We also pulled thousands more function names from other PS3 games and debug builds into our private PS3 code library, including a full linker map from one prototype.

## 2026-10-08 11:59 PM CDT — Another round of emulator fixes, and saving every function name we find

- A third round of fixes to our private test emulator found a cache that sometimes handed back old graphics memory. Fixing it made one more of Saber's real-PS3 tests match the console completely, without breaking anything that already matched.
- Two tests still show the old value. The next round adds a step-by-step trace to find out exactly why.
- We looked inside two more PS3 games for function names. Neither had a normal symbol table, but one kept thousands of names in its engine's own lookup list. Every name we find, from any game, now goes into our private PS3 code library, even when it doesn't apply to inFAMOUS.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
