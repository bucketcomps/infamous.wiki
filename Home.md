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

Last updated: 2026-10-05 9:56 PM CDT

## 2026-10-05 10:28 PM CDT — New vector-copy C bank; changed main and busy CI correctly prevent a source push

- New004d5e78 snapshots an aligned16-byte block at source+150 and returns the full64 original unaligned
 guest address. Actual4,000/stub-return failure/verified record and native2,080 checks pass;
 fixed-flags byte mismatch/finite-test limits retained. Distinct from earlier004d5268 at+AA0.
- Main changed9bfb→48ec before push; fresh-root copy and vector-zero banks now each count local4,074
 with different added rows. Accepted count remains4,073; zero rebank adds no global function.
- Parent measured4,085 addresses across thirteen mixed committed sets: onlynewcopy beyond4,084,
 not one head/globalratio. Earlier getter-duplicate correction and all old evidence remain intact.
- Root/CI guards refused before any source push or PR; CI still running. Fresh unchanged-main and
 empty-CI checks required, while independent C work continues. No approval/result invented.
- All lead renderer/photos/runtime/probe history below is untouched; no pixel/hardware credit borrowed.

## 2026-10-05 9:56 PM CDT — Renderer follow-up merged: 419/536 draws on main

- The texture mip-tail recovery and the anisotropy, vertex-op and EX2 work are now on main, with both CI runners green and the independent review ACCEPT.
- Filed: the committed renderer must deduplicate textures before it can render the full 419-draw frame without a scratch build.
- Filed: one old test fails only on this workstation, which blocks local pre-push checks. It does not affect GitHub CI.

## 2026-10-05 9:46 PM CDT — Another real C copy repair banked locally; source PR waits for a free CI slot

- New004d5268 copies an aligned16-byte block and returns the **full64 original unaligned guest address**.
 Actual4,000-case control/stub-return failure/verified isolated record and native1,056 cases pass;
 fixed-flags byte mismatch and finite/type limits remain, no hardware/all-input claim.
- Local5dbf branch4,074=acceptedcurrentmain4,073+onlycopy. Current-root vector-zero was freshly checked
 too but adds zero global functions. Same4,074 numerators are different source sets, not one4,075 head.
- Parent measured4,084 addresses across twelve mixed committed sets: onlynewcopy beyond4,083,
 not an acceptedhead/globalratio. Getter-duplicate correction and all older evidence below retained.
- Serial source release is now explicit, but an actual renderer CI run is in progress: no competing source
 push/PR yet; fresh all-CI-empty check required. Independent genuine C work continues meanwhile.
- All lead renderer/photos/probe/runtime history is untouched; source banks borrow no pixel/gameplay credit.

## 2026-10-05 9:10 PM CDT — One genuinely new source function; duplicate-getter proposal corrected

- New0038b838 C correctly zeros16 bytes at a16-byte-aligned address. Native256 passes; old C fails240
 misaligned cases. Actual4,000/stub memory failure/isolated verified record are **DEGENERATE one outcome**,
 not all-input/address-varied proof; fixed-flags byte mismatch remains. Memory-only, no newly defined return.
- **Correction:** getter00546688 already existed in R64537ad. Full CSV membership caught the missed
 novelty before credit; getter rebank and earlierzero quality refresh each add **zero global functions**.
- Parent measured4,083 addresses across eleven mixed committed sets: only0038b838 new beyond4,082,
 not one head or global ratio. Forgotten own mirror-page hashes were corrected under unchanged strict checks;
 baseline pins valid, failures retained. No source push/merge release inferred.

## 2026-10-05 8:56 PM CDT — Renderer v5 merged; 419 of the frame's 536 draws now renderable (review ACCEPT)

- The renderer work is merged into main: shader ops, real RSX render-target state and the full-frame census, with CI green on both runners.
- Next PR, reviewed and waiting to push: missing small texture mips come from the game's own packages, but only when every captured level is byte-identical.
 Anisotropic filtering, more vertex-shader ops and EX2 take the census from **141 to 419 of 536 draws**.
- An independent DeepSeek review re-counted the census (419 / 117 / 0), checked that no safety refusal was removed, and passed all six checks.
- Anisotropy is labelled **approximated** until the hardware probe measures it. The 117 draws still refused hit register aliasing or unwritten lanes, and those stay refused rather than guessed.
- New probe question list: **118 hardware questions** (9 top priority, including clock source, SPU wake, shader register overlap, aniso and vblank/flip).
 The next probe release (RC4) is planned from that list, so it skips failed tests instead of dying and resumes after a crash.
- Still a captured-frame replay, not the game running natively. It earns no decomp or gameplay credit. Before/after below: chain-link fences, asphalt, a barrel and a character head fill in; the sky, city and the rest of the body are still missing.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
