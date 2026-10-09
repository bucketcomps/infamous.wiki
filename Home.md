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

Last updated: 2026-10-08 11:09 PM CDT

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

## 2026-10-08 8:08 PM CDT — Saber's real-PS3 graphics tests are in, and they're already paying off

- **Saber ran seven graphics tests on a real PS3**, and every one came back complete. On every test the real console did something the emulator doesn't, in small but important ways: how it rounds colours, how its shader registers work, how it blends, and what a draw sees when it reads its own image.
- **This is why we test on real hardware.** Those answers replace guesses in our renderer and our builds, so they draw the game the way a PS3 does, not the way an emulator does. An independent review re-checked every result before we act on it.
- **More tests are ready:** three more are built and passed our checks, and a batch of seventeen small follow-up tests is being checked now. Thanks, Saber!
- **The verified count stays at 4,074 of 21,054 functions.**

## 2026-10-08 6:30 PM CDT — Our renderer's core is now part of the main project

- **The renderer core landed:** the native renderer work behind the lit crater frames (texture formats, lighting rules, the GPU drawing path and its safety checks) is merged into the main project. An independent review checked that every safety check it changed still has an equivalent or stronger one.
- **Three more real-PS3 test programs built** for Saber, covering shadow sampling, a special texture format and how frames queue up for the screen. They go out once they pass our emulator test-run and a safety review.
- **The verified count stays at 4,074 of 21,054 functions.**

## 2026-10-08 4:11 PM CDT — The crater in 4K, the start of our own graphics effects, and real-PS3 timing from Saber

- **The crater in 4K:** our renderer drew the fully lit crater at 3840x2160 with the 4x texture pack. To get there we fixed how it scales up: the extra resolution used to trip one of its safety checks.
- **Our own effects system:** the renderer can now run extra graphics effects built right into it (no outside tools), switched on and tuned from a settings file and easy to add to. First up: tone mapping, bloom, ambient shadowing, fog and depth of field. The goal is everything our earlier Blender showpiece had, and more.
- **Honest result: the first effects looked worse** — blurry and washed out. So for now anything that can blur is switched off: the default keeps only a colour/tone touch, and it measures at least as sharp as the plain image. Depth of field will come back only when it is done properly.
- **4x textures were softer at normal resolution** than the game's own textures, because their smaller versions were remade badly. Until the proper fix lands, normal-resolution images use the original textures; the 4x pack still shines at 4K.
- **Real-PS3 timing from Saber, our tester:** measurements from a real console showed exactly how the display refreshes and when frames flip. They exposed a timing bug in our port, which is being fixed now. Thanks, Saber.
- **Three more decomp source contributions merged.** The verified count stays at 4,074 of 21,054 functions.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
