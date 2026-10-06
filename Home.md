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

Last updated: 2026-10-05 11:50 PM CDT

## 2026-10-05 11:56 PM CDT — Accepted source count4,074; another offset300 C copy bank still needs the new-root port

- New004d6120 at offset300 has real16-line aligned-copy/full64 logical-address C repair, actual4,000/
 stub-return failure/verified record/native2,080 cases. Fixed byte mismatch/finite-proof limits retained.
- Its dated418 local4,074 differs from newmain4,074's vzero set, not one4,075 head. Fresh efdf port and
 current-root controls/record are pending. Fifteen mixed sets now contain4,087 addresses, not one head/ratio.
- No competing copy push while CI runs; local source work continues. Every earlier source correction and
 lead renderer/RC4/hardware/media entry below remains intact, without borrowed pixel/runtime credit.

## 2026-10-05 11:50 PM CDT — Source count 4,074 on main; probe RC4 blocked on a real bug found in review

- **Probe RC4 is held back on purpose.** A reviewer found that its emergency "give up and exit" path used the wrong system call: syscall 1 asks for the process ID, it doesn't exit.
 On a real PS3 the safety timeouts would have spun forever instead of quitting. Three earlier reviews and the probe's own test missed it, because the test checked the wrong number against itself.
- The fix cross-checks the number against two public sources and adds a test that can't validate itself. RC4 goes out only after that passes re-review.

## 2026-10-05 11:31 PM CDT — Renderer: textures deduplicated (the change merged); RC4 probe in final checks

- The renderer now loads each distinct texture once instead of once per use. The captured frame needs 289 unique textures (147 MB), not 1,796 uses (1.16 GB).
 Its memory limit is unchanged, and the frame now renders on the committed renderer instead of a scratch build.
- **Proof the output didn't change:** all 1,705 per-draw images (colour, depth and stencil) are byte-identical to the earlier render. An independent review re-compared every one.
- The same PR corrects the status page to the full frame: 425 of 3,521 draws.
- **Probe RC4:** built and safety-reviewed (round 1 ACCEPT). The final build is in an RPCS3 smoke test, with independent reviews of the last changes underway. It goes to volunteers only after those pass.

## 2026-10-05 11:20 PM CDT — Lead now accepts vector-zero PR's exact head; it is not merged yet

- PR remains OPEN/UNMERGED. Acceptedmain4,073 unchanged, zero rebank adds no global function.
 Next copy push still waits for renderer CI; no producer labels/status/admin/merge actions.
- All prior lead hardware/renderer/media history remains intact; no borrowed source/frame credit.

## 2026-10-05 11:15 PM CDT — New copy source bank; source PR has green units but still awaits the lead

- New004d60f8 at offset220 now copies16 aligned bytes and returns the full64 original unaligned guest
 address. Actual4,000/stub-return failure/verified isolated record and native2,080 cases pass;
 fixed byte mismatch and finite/type limits remain. Distinct from earlier150/AA0 wrappers.
- Local branch4,074=acceptedmain4,073+onlynewcopy. Parent measured4,086 addresses across fourteen
 mixed committed sets, not one head/globalratio. Prior duplicate-getter correction remains unchanged.
- Parent actually opened vector-zeroPR:
 both exact unit jobs green, but protectedlead-review awaits leadacceptlabel. Bot approval is not lead ACCEPT.
 No merge/override; rebanked zero adds no global function.
- Next copy push was refused while renderer CI runs; local genuine C work continues. All lead hardware,
 renderer/photos/runtime/probe history below is untouched and earns no borrowed source-count credit.

## Explore

- [Home](Home)
- [Devlog](Devlog)
- [Boot Progress Gallery](Boot-Progress-Gallery)
- [How It Works](How-It-Works)
- [Hardware Probe Results](Hardware-Probe-Results)
- [Tools](Tools)
- [Help With A PS3](Help-With-A-PS3)
