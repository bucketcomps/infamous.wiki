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

[Join the community on Discord](https://discord.gg/SJjcX5Yfuy)

Last updated: 2026-10-05 7:32 PM CDT

## 2026-10-05 7:32 PM CDT — Renderer: render targets done; 140 of a frame's 536 draws now wait only on real texture mips

- **Render-target support is in, and checked by a second engine.** The renderer now reproduces the game's real setup, with every value decoded from the game's own GPU registers and cited:
- drawing to two or three targets at once;
- stencil, blending, culling and depth;
- the screen clear.
- **Combined with the shader work, the frame census now reads:**
- 1 draw fully ready;
- **140 draws blocked only by missing small texture mip levels**;
- 395 still blocked, mostly by texture filtering (271) and some pixel shaders (115).
- **Next:** take those missing mip levels from the game's own texture files, byte-matched, never generated. Then replay the frame. That would be our first multi-draw inFAMOUS frame from our own renderer.
- **On the movie freeze:** a separate PS3 recompilation project working on this same game got past the intro movie. Their public notes credit fixes to wait objects, SPU event queues and SPU thread slots, not audio. We're testing those ideas against our runtime now. We read their notes only, not their code.

## 2026-10-05 7:23 PM CDT — Renderer: shader blockers cleared from 412 of a frame's 536 draws; render targets next

- **Six missing GPU shader instructions** are now implemented:
- pixel shaders: "set if greater", log₂, divide-by-square-root;
- vertex shaders: sign, reciprocal, log₂.
- **Draws no longer blocked by shaders: 35 → 412** of 536. 7 more vertex programs and 2 more pixel programs now translate.
- **Checked by a second engine:** it compared every instruction line by line against RPCS3's source and recounted the census itself.
- **Still unknown:** whether the real PS3 GPU matches RPCS3 on edge cases (log of zero, precision). Our research agent Carl is digging into that. Draws that depend on an unclear register-overlap rule are still refused, on purpose.
- **Render targets:** that work has cut render-state refusals from 531 to 0 (`0x13` turned out to be a target selector, not a colour format). The GPU side is being finished. After that, textures (missing small mip levels, filtering settings) are the last blockers before a full captured frame.
- **Fully renderable draws: still 0**, until render targets and textures land.

## 2026-10-05 6:54 PM CDT — Renderer reality check: 0 of a frame's 536 draws render yet, and now we know exactly why

- **One real inFAMOUS frame is 536 draw calls.** We checked every one against our renderer: **none can render today.** We've drawn single captured models, not a full frame.
- **What's in the way,** by how many draws it blocks:
- render-target setup our renderer doesn't support yet (531);
- missing smallest mip levels of textures (353);
- unimplemented pixel-shader instructions (324; one of them, SGT, alone blocks 265);
- texture filtering settings we refuse to guess at (317);
- unimplemented vertex-shader instructions (200).
- **Good news in it:** our captured data matches the game byte for byte for the draws we can check. Every blocker is well-defined GPU behaviour, with no guesswork needed.
- **Now:** the missing shader instructions are being implemented, each with a cited source. We'll re-run the same check after each fix, so you can watch "renderable: 0 of 536" climb.

## 2026-10-05 6:53 PM CDT — Correction: today's "111 movie frames" is not new progress, and we have no pictures of it

- **What we wrote earlier today:** "the intro movie isn't stuck any more: 111 movie frames drawn in one boot". That was **overstated**.
- **What was already true yesterday:** the boot played the intro movie (instructions 450M–586M, see the [Boot Progress Gallery](Boot-Progress-Gallery)), then froze mid-movie from about 630M.
- **What was actually measured today:** 111 full-screen draw calls, about one every 3.27M instructions, through the game's own GPU draw path. We compared that only against a later run that had stalled on movie frame 3. Yesterday's frames were read straight from the video decoder's memory instead.
- **We have no images of today's 111 draws.** That run had frame capture off. So whether they show the right picture is UNKNOWN.
- **Next:** a run with frame capture on, to see what those draws actually show and whether the movie gets past yesterday's freeze.

## 2026-10-05 6:22 PM CDT — Extended probe's first real-PS3 run: 19 sections measured, then our own bug froze it

- **The volunteer ran the riskier extended probe** on their CECH-2001A. The result file is intact (120 MB compressed, checksum matches).
- **All 19 standard sections finished, in just 4 minutes 7 seconds.** That's a full second set of real-hardware measurements: vector-math estimates, float rounding, timing, SPU behaviour and more.
- **Then it hung on the first real-time-clock library call** (`cellRtcIsLeapYear`) in the import-scanner section. That call started but never returned. The probe's 15-minute safety timer saved everything and ended the run, exactly as designed.
- **Most likely our bug, not the console:** the clock library has to be loaded and linked by our own stub generator. We're confirming exactly why before we say so for sure.
- **What it cost:** the last 5 sections (SPURS, graphics/audio, SPU fairness, OS limits, traps) didn't run.
- **One thing we're taking seriously:** after the hard power-off, the console briefly wouldn't boot to the main menu. The volunteer fixed it. We're asking what happened, because nothing ships again until that's understood. The probe only ever writes one new file in a temp folder.
- **Correction to something we said during the run:** we guessed the 15-minute limit was too tight. It wasn't. The first 19 sections only took 4 minutes; the single hung call was the whole problem.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
