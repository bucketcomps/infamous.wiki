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

Last updated: 2026-10-05 8:56 PM CDT

## 2026-10-05 8:56 PM CDT — Renderer v5 merged; 419 of the frame's 536 draws now renderable (review ACCEPT)

- The renderer work is merged into main: shader ops, real RSX render-target state and the full-frame census, with CI green on both runners.
- Next PR, reviewed and waiting to push: missing small texture mips come from the game's own packages, but only when every captured level is byte-identical.
 Anisotropic filtering, more vertex-shader ops and EX2 take the census from **141 to 419 of 536 draws**.
- An independent DeepSeek review re-counted the census (419 / 117 / 0), checked that no safety refusal was removed, and passed all six checks.
- Anisotropy is labelled **approximated** until the hardware probe measures it. The 117 draws still refused hit register aliasing or unwritten lanes, and those stay refused rather than guessed.
- New probe question list: **118 hardware questions** (9 top priority, including clock source, SPU wake, shader register overlap, aniso and vblank/flip).
 The next probe release (RC4) is planned from that list, so it skips failed tests instead of dying and resumes after a crash.
- Still a captured-frame replay, not the game running natively. It earns no decomp or gameplay credit. Before/after below: chain-link fences, asphalt, a barrel and a character head fill in; the sky, city and the rest of the body are still missing.

## 2026-10-05 8:11 PM CDT — Another function's real C repaired and banked locally

- `0x0044f428` now writes four big-endian bytes **and returns the full64 logical destination address**;
 old void C hid that defined result. Actual4,000-case control/stub failure/isolated record and native checks pass.
- Local branch4,074 is acceptedbaseline4,073 +only this function, not a new acceptedmain count.
 Earlier indexed-setter/wide-return repairs were freshly rechecked; rebanking adds no duplicate credit.
- Parent measured4,082 unique addresses across nine mixed-base committed source sets, not one head or ratio.
 Fixed-flags byte mismatch and finite-test/type limits retained; no new source push/merge permission inferred.

## 2026-10-05 8:08 PM CDT — First multi-draw inFAMOUS frame through our own renderer (141 of 536 draws, captured replay)

- **What you're looking at:** a real frame of inFAMOUS, drawn by **our own renderer**, from the game's own recorded GPU calls.
- **141 of the frame's 536 draws**, textured and depth-tested, all in their real positions: rusty scaffolding, a wooden walkway, a cardboard box, dry grass, an awning with string lights, a barrel.
- The black areas are the 395 draws we can't render yet. Not one of them is faked.
- **How we got here today:** in one day, this frame went from **0 renderable draws to 141**:
- six missing GPU shader instructions;
- the game's real render-target setup;
- the missing small texture mip levels, recovered byte-for-byte from the game's own texture files, never generated.
- **Watch it build up,** 20 draws at a time:
- **Honest labels:**
- This is a **replay of a captured frame** (an RPCS3 capture of the real game), not our boot running the game. It's partial. Exact match to real PS3 pixels is still unknown.
- Zero Vulkan validation errors.
- The texture recovery was independently re-checked by a second engine, which reproduced all 827 recovered mip sets byte-for-byte.
- **Next:** texture filtering (271 draws) and the remaining pixel-shader gaps (115). Each one fills in more of this picture.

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

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
