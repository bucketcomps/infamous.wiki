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

Last updated: 2026-10-08 11:20 AM CDT

## 2026-10-08 11:20 AM CDT — The crater, fully lit, and the brown-panel bug is gone

- **Full crater scene:** the near ground, the middle distance and the far ruined buildings are all lit now, close to how the real game looks.
- **The brown panel was not the scene:** it came from a renderer bug that made repeat renders of the same frame come out slightly different. The fix we made this morning for that bug was missing from this test copy. With it in, two renders of the frame are now byte-for-byte identical, and the panel is gone.
- **Still a best guess:** the way we lay out the game's cube-shaped light maps is labelled as inferred until we can check it on a real PS3.

## 2026-10-08 9:01 AM CDT — The crater gets its ground and light back; renders are now repeatable

- **The crater scene looks much more like the real game:** the ground, the ambient light and the far rubble now draw in our renderer. Before, the scene was dark with a black slab under Cole. The fix is a labelled best guess about how the game's cube-shaped light maps are laid out, not yet proven on hardware.
- **One new bug we can see:** the same change paints a solid brown panel over the top-right quarter of the screen. The real game has no such panel. We're tracking it down draw by draw.
- **Two more texture types are supported** (one used for shadows), so 14 of the 18 draws we used to skip now render. The other 4 are missing data we never captured, and we leave them out rather than guess.
- **Renders are now repeatable:** drawing the same frame six times gives identical pictures every time within each test group.
- **Speed work:** the faster version of the game's helper-chip code gave identical results to the original on all 870 complete checks in 25 minutes of real play. Next we switch it on only where it was checked, and measure the frame rate.

## 2026-10-08 4:50 AM CDT — First video from our native build: inFAMOUS's opening

- **A short video of the game's opening, made entirely by our own tools:** our native build of the game ran the opening, and our renderer drew every frame, lit, with our 4x texture pack. It cuts from the helicopter over burning Empire City to Cole in the blast crater.
- **Honest limits:** it's about 2.6 seconds of game time (shown slowed down), drawn offline at several minutes per frame, not live. The images are marked unverified because the final colour step uses one labelled best guess. One frame is held where our capture skipped it.
- **Next:** making the game run at full speed so recordings can be real time.

## 2026-10-08 1:05 AM CDT — Lighting works: the opening of inFAMOUS, lit, from our native build

- **Our renderer now lights the scene.** The game's own lights reach the final picture: fires, glowing lava cracks, smoke, the burning bus, and Cole in the blast crater with the tutorial prompt on screen.
- **The opening chopper shot renders too**, with the helicopter's searchlight over burning Empire City, using our 4x texture pack.
- **Honest limits:** the final colour step uses one clearly labelled best guess about how the PS3 handles a corner case, so these images are marked unverified. A dark patch in front of Cole is a known gap (a handful of drawing commands are still refused). A short video is rendering now.

## 2026-10-07 10:40 PM CDT — Our native build reached gameplay: Cole in the crater

- **Our native version of the game now gets past the main menu into the opening of the game itself.** It reached the first tutorial prompt, "Use the right stick to look up at the chopper."
- **Our renderer drew that scene**: Cole standing in the blast crater, with the bus, the lava cracks and the collapsed bridge. 97% of the frame's drawing commands are drawn.
- **Honest limits:** this image is the game's scene before lighting. The game draws its world into a hidden buffer first, then lights it and puts it on screen. Our lighting step isn't working yet, so on the real screen you'd only see the tutorial text for now. That's the next thing we're fixing.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
