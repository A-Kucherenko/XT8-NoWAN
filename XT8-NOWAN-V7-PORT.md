# XT8-NoWAN V7 — port to GNUton 3004.388.13_2 beta1 (experimental build)

**Date:** 24 December 2026. Hardware validation pending. V7 is a separate source/build candidate, not a replacement for the tested v5.1 wired baseline. No firmware has been flashed.

## Reproducible migration / Методика перенесення
| Role | Exact commit |
|---|---|
| Old upstream base (388.11) | `163144cb84a5b0a518dbb0383a44e4420374290b` |
| Our V6.1 source | `201b5daddb1a0c0e6d6b5283995222c161d2db5d` |
| New upstream base | `77930665b830748948575d13b6dfc7f65177fdb4` ([GNUton 388.13_2 beta1](https://github.com/Asuswrt-Merlin/asuswrt-merlin.ng-3004.gnuton/releases/tag/3004.388.13_2-gnuton0_beta1)) |

Do not replace the new source with old files wholesale. Calculate the old upstream → our source delta first, exclude old release notes and packaging from the feature merge, compare each old/current/new blob SHA, and perform a three-way merge for overlapping source files. Review the resulting differences specifically against the new upstream. This migration is rooted directly at the **new upstream commit**, not a copy of an old entire firmware tree.

Повторюваний процес: знайти точний старий upstream baseline, зняти список власних змін, порівняти три версії кожного файлу, перенести тільки наші правки, перевірити результуючий diff і зібрати нову версію. При конфліктах зупинятися й перевіряти семантику, а не механічно вибирати ours/theirs.

## Port inventory
- Six existing source files unchanged between old and new upstream: bp_parsing.c, enet.c, boardparms_47622.c, rom/Makefile, broadcom.c, Advanced_FirmwareUpgrade_Content.asp. Reused the exact reviewed V6.1 blobs.
- One added source file: rc/xt8-aimesh-trace (preserved).
- Seven three-way merges: rc/Makefile, httpd/web.c, rc/init.c, rc/lan.c, rc/services.c, rc/watchdog.c, rom/webs_scripts/merlin_webs_update.sh. All merged with zero textual conflicts. Inspected all merged diffs.
- DNSSEC KSK-2024 (38696) is already present in new upstream services.c. Verified it occurs exactly once; **not** reapplied.
- New upstream updater URL, release-note behavior, and theme/security changes remain intact. Updated SCRIPT_VERSTAG to 26122413 for custom updater behavior, as required by that script's version convention.
- Adapted the new upstream Images workflow for explicit RT-AX95Q-only test builds, keeping upstream theme checks as a prerequisite. No automatic tag builds, no automatic release, no published update feed. Verifies checkout SHA, a nonempty RT-AX95Q .w, existing MD5 and generates SHA256SUMS.txt and SOURCE_COMMIT.txt.

## Validation
- Exact upstream source blob hashes verified. All 15 changed files (14 feature paths and workflow) represented by the standalone [port patch](patches/xt8-v7-388.13_2-nowan.patch).
- Local `git apply --check` and `git am` passed against the selected-file new-upstream baseline; resulting tree identical.
- `git diff --check`, updater and diagnostic shell syntax, workflow YAML + shell syntax, single-model matrix and isolated updater marker tests passed. Full firmware compilation and upstream theme checks still need CI verification; no live router tests.
- Patch SHA-256: `bf203e54ff72383d8d3ea3542f937b205b0b9b7203ff02597295be9b8646fd33`.

## Scope and compatibility
Only ASUS ZenWiFi XT8 V1 with Board ID RTAX95Q_2. Do not use on XT8 V2 or unknown revisions. Retains V6.1 NoWAN and conditional DPSTA behavior, including the reserved eth1, LAN1 remap and diagnostic observer. No new experimental PHY/backhaul changes. Retains local online update protections and ordinary manual image validation. Remote AiMesh updates initiated by an unmodified parent and third-party auto-updaters are not qualified; avoid those during testing. V7 uses the fresh upstream beta, not a stable release. No claims of tested hardware, long-term stability, or confirmed wireless backhaul.

Робочі релізи V5.1, V6.0 та окрема V6.1 залишаються незмінними. V7 — експериментальна збірка на новій базі з оновленнями upstream, збереженням нашого обходу WAN PHY та локальних захистів від несумісного оновлення. Після CI потрібне тестування саме на сумісному обладнанні.
