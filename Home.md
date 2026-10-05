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

Last updated: 2026-10-05, 3:50 AM CDT

## 2026-10-05 3:50 AM CDT — Timer stall fixed and verified; scripted button presses for unattended boots

- **The timer stall wasn't a real deadlock.** The game was waiting on a 250 ms timer while one of the helper chips kept working. Our deadlock detector counted that real progress as "stuck" and gave up too early. Fixed for every kind of timed wait we support. A second engine checked that real deadlocks are still caught, and that a 250 ms timeout fires at exactly 250 ms, not a tick early or late.
- **Boot 5 is running with that fix** to prove it on the real game past the old stopping point (231.7M instructions).
- **Scripted button presses.** Controller, keyboard and mouse support has existed since Oct 1 (modelled on RPCS3's pad, keyboard and mouse code, PRs and ). What's new is an opt-in script that feeds the existing controller queue on a schedule, so an unattended boot can press START + X the way a player would. On a test boot the game read the controller every frame (about 1,087 reads by 468M instructions) and saw the scripted presses 344 times. Whether that skips the intro movie is being checked now.

## 2026-10-05 3:45 AM CDT — More source banks land; independent pending branches are not one merged count

- **Separate packing/equality source banks are pending:** unchanged packing code preserves its full
 64-bit return; two equality helpers are reviewed only for low32 return bits. Their committed tests
 pass4,000 and fail same-signature stubs, with parent isolated verified/PASS records, not all-input proof.
 Rebased packing branch is **4,070**, its equality child **4,072**; these are distinct pending source sets.
- **The leading copy/comparator publication is still integrating:** its latest committed interim count
 is **4,071**, while the copy row is working publication and earlier complete staged **4,072** is dated history.
 Latest measured committed cross-branch union is **4,074**; **4,075 is expected only after the copy-row
 count commit and another set comparison**, not a single accepted head or formal headline.
- **No renderer progress is borrowed from source counts.** Strict **4/13 and 2/2/0/0**, `screenshot: null`.
 The lead's hardware-clock/vblank, save and public-probe context below remains intact.

## 2026-10-05 3:26 AM CDT — 10 more functions proven: 4,069

- **Main is at 4,069 of 21,054 (19.33%).** These ten were checked a different way than usual: the inputs and outputs of each function were reviewed by hand from its machine code, because the automatic tool refused their shape. A second engine then re-ran every one twice against the original game code and against a do-nothing stub. The real function passed and the stub failed every time.
- **Honest limits, published with them:** six of the ten have branches and one has a loop, so "passes 4,000 tests" means the paths we exercised, not every possible input. Four only ever take one path in testing, so the check proves they aren't empty stubs, not that they're complete.
- **Next in line:** three more (+3) are approved on content and waiting to be updated against the latest main, and one more (+1) is newly submitted.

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

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
