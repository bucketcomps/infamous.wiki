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

Last updated: 2026-10-08 1:05 AM CDT

## 2026-10-08 1:05 AM CDT — Lighting works: the opening of inFAMOUS, lit, from our native build

- **Our renderer now lights the scene.** The game's own lights reach the final picture: fires, glowing lava cracks, smoke, the burning bus, and Cole in the blast crater with the tutorial prompt on screen.
- **The opening chopper shot renders too**, with the helicopter's searchlight over burning Empire City, using our 4x texture pack.
- **Honest limits:** the final colour step uses one clearly labelled best guess about how the PS3 handles a corner case, so these images are marked unverified. A dark patch in front of Cole is a known gap (a handful of drawing commands are still refused). A short video is rendering now.

## 2026-10-07 10:40 PM CDT — Our native build reached gameplay: Cole in the crater

- **Our native version of the game now gets past the main menu into the opening of the game itself.** It reached the first tutorial prompt, "Use the right stick to look up at the chopper."
- **Our renderer drew that scene**: Cole standing in the blast crater, with the bus, the lava cracks and the collapsed bridge. 97% of the frame's drawing commands are drawn.
- **Honest limits:** this image is the game's scene before lighting. The game draws its world into a hidden buffer first, then lights it and puts it on screen. Our lighting step isn't working yet, so on the real screen you'd only see the tutorial text for now. That's the next thing we're fixing.

## 2026-10-07 9:02 PM CDT — First 3D scene from our own native build: Empire City

- **Our natively running version of the game drew Empire City in 3D**, and our own renderer put it on screen: the Archer Square plaza behind the title screen, with its buildings, trees and signs.
- **Honest limits:** about one in nine of that frame's drawing commands are drawn so far. Lighting, shadows and the sky aren't done yet, which is why the sky is black. Those are the next renderer pieces.
- The game itself runs at full speed up to this point, and our tools can now capture and draw these heavy 3D frames.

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

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
