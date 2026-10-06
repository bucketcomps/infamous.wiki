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

Last updated: 2026-10-06 1:08 AM CDT

## 2026-10-06 1:08 AM CDT — Renderer: 2,595 of the frame's 3,521 draws now render, including the HUD (review ACCEPT)

- The full captured frame (3,521 draws) now renders **2,595 draws** on our own Vulkan renderer: up from 425 a few hours ago, with 0 validation errors on the 3090.
- **New on screen: the HUD.** The health/energy ring, the electric power meter and the minimap render on their own layer, through the game's real shaders. They aren't composited onto the scene yet.
- Also new: 2,001 shadow-map draws now render (depth only), but nothing uses them yet, so the main scene image looks the same as before.
- What made it work: depth-only passes, surfaces of any size, alpha testing, and clears that cover only part of a buffer. Areas we don't know the contents of stay marked unknown, never assumed empty.
- An independent review re-counted the frame (2,595 / 926 / 0), checked that no draw reads an unknown area, and rendered it.
- Still missing: 926 draws, mostly shader features. They include the sky, lighting and post-processing.
 Still a captured replay from RPCS3, not our boot running the game, so it earns no credit. Clear-scissor behaviour and anisotropy are labelled unknown or approximated until the hardware probe measures them.

## 2026-10-06 12:36 AM CDT — Offset300 source PR opened; CI and independent lead review pending



## 2026-10-06 12:24 AM CDT — Current-root copy branch verified at4,075; acceptedmain still4,074



## 2026-10-06 12:18 AM CDT — Main4,074 both post-merge units green; current-root copy bank reverified

- Acceptedcount4,074 unchanged; final local4,075 publication head still pending. Rebank adds zero global
 functions, fifteen mixed4,087 unchanged. Different SPUhardware CI is busy: no copy push/PR claimed.
- Earlier running status and all lead/source/media history below remain intact; goal21,054 unfinished.

## 2026-10-05 11:56 PM CDT — Accepted source count4,074; another offset300 C copy bank still needs the new-root port

- New004d6120 at offset300 has real16-line aligned-copy/full64 logical-address C repair, actual4,000/
 stub-return failure/verified record/native2,080 cases. Fixed byte mismatch/finite-proof limits retained.
- Its dated418 local4,074 differs from newmain4,074's vzero set, not one4,075 head. Fresh efdf port and
 current-root controls/record are pending. Fifteen mixed sets now contain4,087 addresses, not one head/ratio.
- No competing copy push while CI runs; local source work continues. Every earlier source correction and
 lead renderer/RC4/hardware/media entry below remains intact, without borrowed pixel/runtime credit.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
