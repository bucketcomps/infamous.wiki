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

Last updated: 2026-10-07 6:35 PM CDT

## 2026-10-07 6:35 PM CDT — Our native version reaches the main menu, and the title runs at full speed

- **Our natively running version of the game now plays its main menu music.** After the intro and the first-time install, it reaches the title screen. When it receives START and X presses, it opens the inFAMOUS main theme, the music that plays on the main menu.
- **It runs at real-time speed up to the title screen**, about 32 frames a second, after we moved the PS3's helper-processor task system from slow emulation onto native code.
- **The title screen's 3D city is very heavy** (around 10,000 drawing commands per frame). Our own frame-saving tool was what made it crawl there; with it switched off, the game keeps going.
- **We can see the game's frames:** the intro logos and title, drawn by our own renderer with an upscaled texture pack, and now about 35× faster to view than this morning. Live viewing at full speed is next.
- **Proof work:** the hottest maths function in the intro (sine/cosine) now proves out from the committed code alone, after an independent review caught a missing file. It's in final review.

## 2026-10-07 1:13 PM CDT — A faster route to playable, and honest speed numbers

- **New plan for getting to gameplay:** we're building on our own natively running version of the game, which already plays far past the intro. It runs at full speed. Our proven functions will be swapped into it one at a time, each checked live against the original as it runs. Our slower, exact boot stays as the referee that proves each piece.
- **Plain truth on speed:** we measured our new native play mode and it is **not faster yet**. Most of the time goes to the machinery around the code, not the code itself. That's why we changed course above.
- **That native version is close to the next big step.** It used to stop right after the intro. Now it gets further into the game's background work, and we've traced the remaining stop to one specific part of how the game hands out work to its helper processors.
- **Our exact boot is past the wall it was stuck on** and is working through the game's first-time install. Two fixes it needed (reading folders on the disc, and a self-check in native play) passed independent review and are on their way in.
- **Better tools:** we're building our own improved analysis tooling for PS3 code, so each function starts from a cleaner first draft. What we prove feeds back in to make the next draft better.
- **Console tests:** a tiny new screen test (under a minute) is ready, to find out why the last graphics probe froze on a real PS3. Small one-question tests from now on, instead of big ones.

## 2026-10-07 9:55 AM CDT — The boot breaks through the flip-358 wall; three more pieces merged

- **Our own boot got past the wall it had been stuck on.** At the end of the intro, the game saves its icons and stamps their dates. That used to stop us cold. Now it goes through cleanly, and the game moves on to its first-time install step (copying data from the disc to the hard drive). That's the next thing we're teaching our boot to do.
- **Three pieces merged today:** a fix to how game threads wait on each other, the new native play mode, and a fully checked file-path function (the first function from tonight's "hottest code" list to land).
- **The hottest code in the intro is being rebuilt as proven C.** The sine/cosine routine (about a fifth of the intro's CPU time) now passes every test, including the tricky ones like infinity. The memory-copy routine (about a quarter) passes thousands of checks too, and so does a near-identical variant. Each goes through an independent review before it counts.
- **Our checker got stricter.** It now notices effects it used to miss, so a broken copy of a function can't sneak through.
- **A volunteer's console ran our graphics probe to the end and saved everything safely.** It also showed us exactly where the probe gets stuck (its very first picture), and that console gave identical answers to its earlier runs across millions of measurements. Next come lots of small, one-question probes instead of one big one.
- **Plain truth on speed:** today's speed work isn't in a running boot yet. Native play found a problem in its own self-check and refused to run (as designed). That's fixed and in review.
- **What these pictures are:** the game's own rooftop scene (the geometry, the city, the harbour) taken from one captured frame and re-lit with offline ray tracing, using an upscaled texture pack. Think of it as "what a fully modded screenshot could look like". It's artwork, **not** our game running, and not counted as evidence. Our real renderer draws this frame at 4K; this extra lighting isn't real-time. (full push-in video (media omitted from public export))

## 2026-10-07 2:59 AM CDT — Checking our own work: one function sent back, one report corrected

- A math function we thought was finished (sine/cosine, about a fifth of the CPU time during the intro movie) went to a second, independent AI reviewer. The reviewer **rejected** it. It matches the game on 2,000 of 2,000 normal inputs, but we haven't proven what happens when the input is infinity. It doesn't count until that case is proven too.
- Our audit of the console test data was re-checked from scratch by a different engine. The headline count reproduced exactly: 19.7 million unique measurements. The reviewer corrected three overconfident sentences, including one where we had said another emulator got something wrong. It doesn't. The report now carries those corrections.

## 2026-10-07 2:30 AM CDT — inFAMOUS drawn at true 4K by our own renderer

- One frame of inFAMOUS, drawn by our own from-scratch renderer from the game's real draw calls, at the console's 1280x720 and again at **true 3840x2160**. It's not an upscale filter: every draw is drawn again at 4K, so fence wires, the lettering on Cole's bag, and the HUD text come out sharp.
- **3,405 of the frame's 3,521 draw calls** are drawn. 509 of those use shader rules from the published spec that are still waiting on real-PS3 confirmation; the hardware probe for that is already built.
- **Honest limit:** this is the geometry, texture and HUD pass. The game's sky, fog, lighting and post-processing aren't drawn yet, which is why the sky is black. Here it is next to what players see: ![reference comparison](images/renderer/4k-20261007/reference-vs-native-vs-4k-full.png)
- The input is draw calls captured from the game, not our own boot yet.
- The frame built one draw call at a time, in the game's own order:
- Full frames: [4K, original textures](images/renderer/4k-20261007/4k-3840x2160-original-textures-composite.png) · [4K, our 4x texture pack (AI-upscaled colour maps)](images/renderer/4k-20261007/4k-3840x2160-4x-texture-pack-composite.png) · [native 1280x720](images/renderer/4k-20261007/native-1280x720-composite.png) · [original vs 4x pack crops](images/renderer/4k-20261007/4k-original-vs-4x-textures-crops.png) · the frame built one draw call at a time (MP4) (media omitted from public export) · [X-ray: wireframe / depth / per-draw colours](images/renderer/4k-20261007/xray-2x2-normal-wireframe-depth-falsecolour.png)

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
