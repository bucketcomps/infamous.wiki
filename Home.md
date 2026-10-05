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
the Sony and Sucker Punch splash screens in diagnostic runs. We measured
844,920 instruction results on a real CECHL01 PS3 to model the Cell chip's
approximate answers exactly. This is work in progress, not a playable release.

Bring your own legally obtained copy. No game code, assets or keys are distributed.
Screenshots document progress only.

Last updated: 2026-10-05, 3:12 AM CDT

## 2026-10-05 3:12 AM CDT — Screen-refresh stall fixed on the real game; the next stall is a timer; 4,059 proven

- **The refresh stall is fixed.** The new hardware-timed clock had stopped at 231.3M instructions, waiting for a screen refresh that never came. The refresh deadline existed, but three idle things (a waiting trophy callback, a paused helper chip, and its timer) counted as "busy", so time never moved forward. Those exact idle states are now allowed to let time pass; anything ready to run still blocks. A second engine tried five ways to break it and found none.
- **Proven on the real game:** boot 4 got past that point with 3 frames shown and 2 draws, where boot 3 had 2 and 1. Its save points landed at exactly the same instruction counts as the last boot, so runs are reproducible.
- **Next stall, same family:** 0.4M instructions later the game waits on a 250 ms timer that never runs out. Rather than fix these one at a time, every kind of timed wait is being checked at once. A save just before the stall makes each test fast.
- **More functions proven: 4,059 of 21,054 on main** (+32 merged). Ten more are approved (4,069 once merged), and four more are in review. Every one is re-run against the original and against a do-nothing stub by a second engine.

## 2026-10-05 1:26 AM CDT — The new clock saves, then waits forever for a screen refresh; more functions proven; a public site and PS3 probe

- **The hardware-timed clock now survives saving.** Two kinds of game state it couldn't store before (a refresh wait, and the game's trophy setup caught halfway) now save and resume exactly. A second engine tried 14 ways to break that and every one was refused. The real boot saved at 173.7M and 225.6M instructions.
- **Then it found the next bug.** At 231.3M instructions the game waited for a screen refresh that never came: only 2 frames had been shown. On a real PS3 the TV refresh ticks every 1/59.94 s no matter what; our model only moved time forward in some kinds of waits. That fix is being built now, and there's a save 5.7M instructions before the stall to test it fast.
- **More functions proven:** 4,027 of 21,054 are on main. 32 more are approved, which makes 4,059 once they merge. Another 13 are being checked; each new function is re-run against the original and against a do-nothing stub by a second engine before it counts.
- **Getting past the intros:** a new controller-script feature presses START and X the way a player would, starting from a save point, to skip the movies and head for the first 3D scene.
- **Busy-wait shortcut hung** after ~200M instructions, so it stays off.
- **Public now:** this site and wiki, our RPCS3 fork [rpcs3-repro](https://github.com/deucebucket/rpcs3-repro), and a [PS3 hardware probe](https://github.com/bucketcomps/ps3-hwprobe): one run on a HEN/CFW console records what its Cell CPU really returns.

## 2026-10-04 10:00 PM CDT — Why the movie crawls: our clock and the missing screen refresh. Both being rebuilt

- **The movie plays slowly for two different reasons.** One is expected: we run the game one instruction at a time in Python (about 71,000 per second; a real PS3 does billions), so everything takes ages on the wall clock. The other is a real bug in our model: **inside the game's own world** the movie is ~27× too slow, because the game redraws the screen 55 times per movie frame instead of 2.
- **Cause 1, the clock:** our model counts **1 microsecond of game time for every instruction**. A real PS3 does over a thousand instructions in that microsecond, so the game's sense of time races ~1,000× ahead of the work. To the game, the video decoder looks hopelessly slow, the sound buffer keeps running dry, and timeouts fire far too early.
- **Cause 2, no screen refresh:** a real PS3 shows a new frame only on the TV's refresh, 59.94 times a second. **Our model has no refresh at all.** A frame is shown the instant the game asks.
- **Being built now:** a hardware-scaled clock plus a 59.94 Hz refresh on that same clock, behind a switch that's off by default, so nothing changes until it's proven. The pass mark: the movie plays at ~30 frames per second of *game* time with ~2 refreshes per frame.
- **Speed work, separate:** the main processor spends most of its effort asking "is the decode done yet?" in a tight loop. A shortcut that skips that loop **exactly** (the game sees identical numbers) is built, and two boots, one with it on and one off, are running side by side to prove the game can't tell the difference and to measure the gain. Native helper-chip code measured ~1.35× faster.
- **Save points:** saves now split giant lists across several checked files (format v4), after a save at ~750M refused because one log outgrew a single file.

## 2026-10-04 7:18 PM CDT — Measured: the movie isn't frozen, it's playing in slow motion

- We read the movie's own frame counter out of three save points: **frame 5 at 400 million instructions, 12 at 500 million, 18 at 600 million** (of 353). It keeps moving.
- The "frozen" picture is the Sony card's long still section (frames ~24 to ~140 are nearly identical). At this pace the movie needs about 5 billion more instructions to finish: roughly a day of run time.
- **Why so slow:** the game draws about 55 screen refreshes per movie frame, where a real PS3 draws 2, so the video runs ~27× slower than the game's own clock. Something is pacing the movie: either the video decoding (which seems to run on just one helper chip) or the sound clock the movie syncs to. That's the next thing to measure.
- **Save points proven end to end at full size:** a fresh process resumed from the 500M save and saved again at 600M.

## 2026-10-04 6:49 PM CDT — Correction: the boot stalls *inside* the splash movie, before the Sucker Punch logo

- **What I got wrong at 6:33 PM:** I said the game "finishes the intro movie, then holds its last frame" and that "the Sucker Punch logo comes next". Measuring the movie file itself shows that's wrong. `splash_america.bik` is **one** 11.8-second movie (353 frames): the Sony card for the first ~5 seconds, then a white flash, a star burst, and the **Sucker Punch logo** for the rest. Our boot never shows any of the Sucker Punch half.
- So the picture we're stuck on is **not** the movie's ending. Playback stops partway through and keeps showing a Sony-card frame.
- **Not a lock deadlock.** A separate investigation (reviewer, read-only) traced the game's code and RPCS3's reference run: the Bink sound/file threads polling a held lock is **normal** (RPCS3 does the same), and our lock and condition models check out. The real difference is that the game's movie player never reaches its "movie finished" exit, which fits a movie that never finishes decoding.
- **Next:** find out why decoding stops around the white flash, using the save points (no two-hour reboot needed).

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
