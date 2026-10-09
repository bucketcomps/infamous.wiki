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

Last updated: 2026-10-09 4:35 AM CDT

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

## 2026-10-08 11:09 PM CDT — Our test emulator now behaves much more like a real PS3

- We re-ran Saber's real-PS3 graphics tests on our private, fixed emulator build. It now gets far more answers exactly right than the stock emulator, and four of the seven tests match the real console completely.
- The tests also showed where a fix was written but never actually used. That gap is next on the list, along with one small rounding rule for colours.
- An older batch of processor accuracy fixes had been sitting on a side branch. It is now in the build too, so nothing we've already learned gets lost.
- One more large game function (a standard checksum routine) has been rewritten in C and independently checked. It now goes to the banking review.

## 2026-10-08 10:04 PM CDT — The first pieces of our own decompiled code now run inside the game

- **Our testing build ran the game with two of our decompiled functions doing the real work**, in place of the machine-translated versions, and it played through to the menu normally. This is the start of the plan: as the decomp proves more of the game, our own code replaces more of the translated code, one batch at a time, until the game runs entirely from our source.
- **Every swap is checked first.** Before a function is switched on, it runs side by side with the original over thousands of real calls and has to agree on everything the rest of the game can see. An independent review then signs it off.
- **It's already catching problems in the translated code**: one of our functions follows the PS3's maths rules more faithfully than the machine-translated version did.
- **The verified count stays at 4,074 of 21,054 functions.**

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
