# Food Health Reference Archive

Private reference archive for Foundry Bell research on food, ingredients and health content online. Created 2026-12-05.

This is a **reference archive, not a product**. It is deliberately separate from the `ingredient-lookup` app and from the 530,805-row product database — nothing from that build lives here, and nothing here goes there.

## What is in it

- `reports/social-accounts-2026-12-05.md` — cross-platform research on health / food / ingredient social accounts: credentialed educators, label-reading and grocery-aisle accounts, the AI-generated "inside your body" visualisation swarm, AI illustration accounts, myth-busting counter-voices and niche communities. Includes the Taxonomy A–F and ecosystem analysis.
- `reports/social-accounts-key-findings-2026-12-05.md` — dated key findings from that sweep.
- `reports/academics-and-app-reviewers-2026-12-05.md` (+ `-part2.md`, `-synthesis-2026-12-05.md`) — academic and food-science voices, food-app reviewers and tool users, non-English scenes, and the official accounts of the scanner apps themselves.
- `reports/health-apps-market-report-2026-11-20.md` — market report on 20+ food ingredient health apps (Yuka, Open Food Facts, EWG, Fooducate, Think Dirty, ZOE, MyFitnessPal, Bobby Approved and more): histories, growth, business models and funnels, how they aggregate ingredient-risk data and score products, and the barcode / data architecture underneath.
- `reports/health-apps-key-figures-2026-11-20.md` — key figures from that report.
- `reports/field-guide-62-accounts-2026-12-05.md` — the 62-account Food Health Creator Field Guide as supplied in the "Map AI food health influencers" chat: the accounts to open first (3DBioScience, Ahmed Ai health, InsideBody Lab 1), the four AI formats, the campaign taxonomy, the full non-English sweep, and the Maldita synthetic-network investigation — preserved verbatim, with provenance, hard-link verification outcomes and the known inconsistencies flagged at the top. This is the material that grew the live database from 20 to 53 accounts.
- `reports/ai-viral-accounts-2026-12-06.md` — the most viral AI-generated health personas (Yang Mun, WellnessMaddie, Mother Satori, Ken Remedie, Vitality Sphere, Emilio Vega, Nico Reeves / Marlon Cade, Melanskia): followers as dated snapshots, one top post per account broken down beat by beat, with the AI tell and claim risk for each. Filed with the watch board's Dec 6, 2026 AI-personas section (cards 21–28).
- `data/accounts-index.csv` — index extracted from the account tables in the reports (74 rows): name, section, details as reported, source report. The reports are the source of truth; this CSV is a finding aid.
- `data/apps-index.csv` — index extracted from the apps report tables (30 rows).
- `data/field-guide-index.csv` — index of the Field Guide's named accounts (28 rows: the 11 accounts to open first plus the 17 non-English experts, with region and description as supplied). The full 62 entries live in the Field Guide report itself.
- `taxonomy.md` — Taxonomy A–F for health-food social content, verbatim from the social accounts report §7.1.
- `watch-board/` — the Top 20 Food Health Posts watch board: a self-contained page (`watch-board/index.html`) with the 20 selected posts as local video files that play in place.

## Reading rules

- Every follower count in these reports is a **dated snapshot with a named source**. Counts conflict across aggregators and change daily — never quote one without its date and source, and never average conflicting counts.
- Credential claims are kept separate from verified credentials throughout. "Dr." in this niche can mean MD, DO, PharmD, DC, ND, PhD, or nothing at all — check the verified column before repeating a claim.
- Individual health claims made by the accounts catalogued here are **unverified** unless a report says they were checked against a primary source.

## Editing

Any AI agent or person editing this archive follows `AGENTS.md` in this repo.

- `reports/deconstruction-framework-v3-2026-12-06.md` + `reports/deconstruction-integration-ledger-2026-12-06.md` — the 30-proposal deconstruction framework integration: computed signatures per board, phased 12-hour programme.
- `reports/deconstruction-p14a-bpm-2026-12-06.md` — P14A BPM pass: librosa tempo, BPM buckets and beat-cut alignment for all 19 boards, with instrument, verification cross-checks and limits.
- `reports/deconstruction-p8-colour-drift-2026-12-07.md` — P8 colour drift: panel-level CIEDE2000 drift log for the 9 AI-involved boards (per-panel Lab + consecutive steps), human-captured comparison set, and the scene-inclusive limit (object/character drift = n/d).
- `reports/deconstruction-p17-loop-all46-2026-12-07.md` — P17 loop extension: first/last-frame SSIM + mean per-pixel CIEDE2000 for all 46 videos (stated re-implementation; Phase 1 script not retained), comparison against the stored Phase 1 board values, and the replay-multiplier n/d.
- `reports/deconstruction-r0-gate-2026-12-07.md` — R0 research gate closing report: ELAN/PySceneDetect/VBench verified first-hand, SynthForensics citation fix confirmed, tool feasibility (PySceneDetect PASS; ina/WhisperX/videocr FAIL with fallbacks engaged), ffprobe+PTS+vfrdet audit of all 46 files (32.mp4 sole VFR), field-defect counts, and the librosa sensitivity verdict (BPM octave-ambiguous, tightness null).
- `reports/film-language-patterns-2026-12-06.md` — measured editing/shot patterns across 113 panels plus the film-language research agenda (re-filed on main 2026-12-07; supersedes branch PR #2).
- `reports/viral-informational-content-operational-database-2026-12-07.md` — the Viral Informational Content Operational Database verbatim (52 coded rules + 150-URL index; 11 placeholder URLs flagged UNVERIFIED), with `reports/viral-operational-integration-2026-12-07.md` (Phase V5 map) and `data/viral-operational-rules-index.csv` (re-filed on main 2026-12-07; supersedes branch PR #3).
- `reports/url-and-coverage-audit-2026-12-07.md` — corpus URL audit: 719 mentions / 550 unique, per-report table, bare-domain and placeholder queues, zero-URL backfill list; detail in `data/url-audit-per-report.csv` + `data/url-master-index.csv`.
- `reports/deconstruction-v4-1-exact-time-2026-12-07.md` — V4-1 exact time: per-file rates/VFR/PTS timelines for all 46 files (32.mp4 sole VFR), boards.json frame fields re-derived as exact integers, PTS durations, and the loop-SSIM reconciliation verdict (Phase 1 values irreproducible; P17 re-implementation governs; Perez/ALBY class flips).
- `reports/deconstruction-v4-2-cut-scores-2026-12-07.md` — V4-2 cut scores: full ffmpeg scene-score series + PySceneDetect Content/Adaptive/Threshold for all 19 boards, 337 candidates adjudicated (cut 314, jump cut 4, caption pop 14, end-of-file 5, dissolve/morph/flash 0); "zero cuts" retired (Zack the only no-boundary board; InsideBody cut-joined at max 0.347); data in `reports/v4-2-data/` + public `cut-scores.json`.
- `reports/deconstruction-v4-3-v4-5-cinemetrics-2026-12-07.md` — V4-3/V4-5 Cinemetrics: shots/beats/events as three separate tables per board (Carvalho panels ASL 87.3 s vs detected beats ASL 6.877 s over 127 intervals); scale shares per shot + per second under a stated primary-scale rule (stored triple-check values superseded on 7/19 boards, reconciliation filed); full scale transition matrices; SIZE cut-line anchors + subject-height ratio n/d; ANGLE split (viewpoint stated 75/113, height 41/113); CAMERA under Salt's rule (18/113 count as movement); TRANS join mechanism + Bordwell relations; Murch ordinal only. Public dataset `cinemetrics.json`.
- `reports/deconstruction-v4-4-tiers-otio-2026-12-07.md` — V4-4 tier timelines + OTIO: seven ELAN-typed tiers per boarded post, slug-keyed (corpus SHOT 113 / BEAT 337 / SPEECH 107 segment-level / TEXT 82 panel-timed / MUSIC-SFX 113 verbatim / INSET-GRAPHIC 25 keyword-rule / CTA 1 distinct candidate — FoodieFun 29.92 s); OTIO 0.18.1 exports per board (Tracks/Clips/Gaps/Markers native, rates from V4-1, zero Transition objects because V4-2 adjudicated zero dissolves), read-back verified. Public datasets `tiers.json` + `otio/`.
- `master-integration-index-2026-12-07.md` (repo root) — master integration index: conversation→repo map, on-main vs branch-only state, known gaps; updated 2026-12-07 (PR #1 merged; PR #2/#3 content re-filed on main; this index landed on main).
