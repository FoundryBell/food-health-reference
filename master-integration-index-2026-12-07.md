# Master Integration Index — health / food / AI / influencer work
Filed 2026-12-07 by Muse personally, from a live audit of both GitHub repos (branch-by-branch file inventory, PR list, commit list). Research date: 2026-12-07. Method: GitHub connector read tools, verified 2026-12-07 ~01:20 CT.

## The two repos (and the one that must stay separate)
- **Private archive:** FoundryBell/food-health-reference — canonical reference archive. Rules: its AGENTS.md (branch + PR, never direct to main; reports are source of truth, data/*.csv are indexes; follower counts are dated snapshots; claimed vs verified credentials separate; no silent detail loss).
- **Public board:** FoundryBell/top-20-watch-board — live at https://foundrybell.github.io/top-20-watch-board/ (index.html, boards.html, boards.json, loop-metrics.json, viral-operational-checklist.md).
- **Separate, by Yogi's order:** FoundryBell/ingredient-lookup — the food app build + 530,805-row product database. Nothing from this archive goes there; nothing from there goes here. 0 commits from this workstream, verified 2026-12-07.

## On main (food-health-reference) — 30 reports in reports/
academics-and-app-reviewers-2026-12-05 (+ part2, + synthesis) · social-accounts-2026-12-05 + social-accounts-key-findings-2026-12-05 · field-guide-62-accounts-2026-12-05 · health-apps-key-figures-2026-11-20 · health-apps-market-report-2026-11-20 · account-expansion-2026-12-06 · ai work: most-viral-analysis-2026-12-06, top5-per-account-2026-12-06 · transcripts-2026-12-06 (46/46) · claude-breakdowns-2026-12-06 · storyboard-standard-2026-12-06 + storyboard-standard-v2-2026-12-06 · practice-workbook-2026-12-06 · watch-board audits ×5 (audit, deepest, paranoid, practice, utility-review, all 2026-12-06) · apparatus-audit-2026-12-06 · wave2-expansion-2026-12-06 (149 accounts) · deconstruction-standard-2026-12-06 · deconstruction-framework-v3-2026-12-06 · deconstruction-integration-ledger-2026-12-06 (the programme ledger) · deconstruction-p14a-bpm-2026-12-06 · deconstruction-p8-colour-drift-2026-12-07 · deconstruction-p17-loop-all46-2026-12-07 · reference-audit-2026-12-07 (incl. supplement; citation catch: arXiv 2602.04939 = SynthForensics, not VBench)
Plus: README.md, AGENTS.md, taxonomy.md, data/ (accounts-index.csv, apps-index.csv, field-guide-index.csv + programme data), watch-board/.

## Branch-only — NOT on main until merged (the standing risk this index exists to close)
| Branch | Adds | PR |
|---|---|---|
| ai-viral-accounts-2026-12-06 | reports/ai-viral-accounts-2026-12-06.md (8 AI personas, cards 21–28) | PR #1 — open, mergeable state was still computing at audit |
| film-language-patterns-2026-12-06 | reports/film-language-patterns-2026-12-06.md (113-panel patterns + research agenda) | PR #2 — opened 2026-12-07 by Muse, clean |
| viral-operational-db-2026-12-07 | reports/viral-informational-content-operational-database-2026-12-07.md (52 rules, verbatim, 150-URL index) + reports/viral-operational-integration-2026-12-07.md (Phase V5-1…V5-6) + data/viral-operational-rules-index.csv | PR #3 — opened 2026-12-07 by Muse, clean |

Rule from this audit forward: no branch counts as "integrated" until its PR is merged to main and the file is verified present on main.

## Conversation → GitHub map
- Research health food AI influencers / Map AI food health influencers (Dec 5 sweeps) → archive reports social-accounts + academics-and-app-reviewers (main); public Space is a view, not the archive.
- 62-account Field Guide (user-supplied) → reports/field-guide-62-accounts-2026-12-05.md + data/field-guide-index.csv (main).
- Choose platform for influencer database → created the private archive itself; board split to the public repo.
- Top 20 watch board work (Dec 6) → public repo (149 accounts, 46 videos, 19 boards) + archive audits/transcripts/breakdowns (main).
- Deconstruction framework (30 proposals) + V4 fifteen proposals → public repo signatures/boards + archive deconstruction-* reports + ledger (main); implementation continues in the 30-min programme, R0 gate first, then V4-1…V4-15, then V5.
- Reference audit chat (Dec 7) → reports/reference-audit-2026-12-07.md (main, commit 210b75f).
- Viral Informational Content Operational Database (Dec 7, user-supplied verbatim) → viral branch / PR #3; public derivative viral-operational-checklist.md (public main, a70aa05); Phase V5 in the programme.
- UPC / food DB conversations → ingredient-lookup + local food-db only, deliberately NOT in this archive.

## Known gaps — never guess over these
- 11 URLs in the viral database contain literal XXXX placeholders (index #66, 71, 88, 92, 107, 110, 123, 133 + TX-01, FR-02 evidence lines): UNVERIFIED. Replace only by finding and opening the real source.
- ELAN manual: fetch failed twice; ELAN specifics are cited at one remove, labelled, until read first-hand via the live browser (R0).
- Drift-saturation second citation is SynthForensics — re-verify before V4-13 cites it.
- Tool feasibility unproven on this CPU-only box: PySceneDetect, WhisperX, inaVAMOS/inaSpeechSegmenter (research licence), videocr/PaddleOCR — R0 tests each on one small file, fallbacks recorded in the ledger.
- Adjudications carried, not silently resolved: CL-04 redundancy = decorative text only (captions are AC/WCAG, separate channel); SD-01 −14 LUFS vs ≈−16 platform figures (measure each file); PG rules are maker practice/heuristic, never measured effects; C2PA spec version differs between the viral DB (2.1) and V4 notes (1.3).

## How future work builds on this
1. Start from the ledger: reports/deconstruction-integration-ledger-2026-12-06.md — first unchecked block, in dependency order.
2. Every new sweep: full report in reports/ first, then extend the CSV index, then a README line — same PR (AGENTS.md §6, §8).
3. Full URLs always; a URL not opened is marked UNVERIFIED, never completed by pattern.
4. Update this index in the same PR whenever a report lands or a PR merges.
