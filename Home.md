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

Last updated: 2026-10-21 12:00 PM CDT

## 2026-10-21 12:00 PM CDT — Platform catches up: helpers get paid, functions get names

- Anyone donating spare computer time in their browser now has every try sent in and counted, and verified work pays out in the site's points. Work that was done before this went live was credited after the fact.
- Finished functions now get real names where the evidence is strong enough, each with a plain-language note on how the name was chosen.
- The site now paces itself: when many helpers are sending in work, it spends its own effort checking and banking that work first, and goes back to preparing new work when things quiet down.
- Live progress remains on **decomp.deucebucket.com**; accounts are invite-only for now.

## 2026-10-19 11:27 PM CDT — Live progress is now on our platform

- Live progress for inFAMOUS, plus eight more PS3 games we have started on, is now on **decomp.deucebucket.com**. It shows how far along each game is and what our machines are working on right now, updated as the work happens.
- The platform is a closed workbench. Anyone can look at the progress; accounts are invite-only for now.
- Questions and chat: our [Discord](https://discord.gg/SJjcX5Yfuy).

## 2026-10-18 10:39 AM CDT — A big LittleBigPlanet reference build, and a list of prototypes to work through

- We found a LittleBigPlanet development build that still has its function names. It gives us real names for hundreds of LittleBigPlanet functions on the site.
- We are keeping a checklist of more than 800 known PS3 prototype builds, to go through one by one and see what each can teach us.

## 2026-10-13 6:24 AM CDT — Our real-console measurements now check the combined build

- The graphics behaviours we measured on a real PS3 are now in the combined build, each one checked as it went in.
- For the CPU's floating-point maths, more than 119,000 measurements taken on a real console match the combined build exactly.
- Testing whether the combined build gets further into the game.

## 2026-10-13 5:42 AM CDT — Pulling all our fixes into one build

- Combining all our improvements, plus the best of the wider PS3 recompilation community, into a single build. Each change goes in one at a time and must compile and pass its tests before the next.
- The first combined build is up and running.

## 2026-10-13 4:51 AM CDT — First runnable install of our native build, and a full clean-up pass

- Set up a first launchable install of our native build. It shows the opening logos and reaches the title in its logic, but the 3D scenes don't reach the window yet. That's being wired up now.
- Started a full integration pass so every fix found so far ends up in one build.
- Pulling in the latest improvements from the wider PS3 recompilation community.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Tools](Tools)
