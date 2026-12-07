# Audit rectification — Top 20 Watch Board

Research date: 2026-12-07. Method: every claim in Yogi's external audit &
evaluation was re-verified against the live public repo
(FoundryBell/top-20-watch-board, main at 108ecd2) by direct source reads,
rendered-DOM counts in headless Chrome, and Muse personally opening the
panel stills for Boards 11, 17 and 20. Fixes shipped in public commit
fb84c36 and verified live after deploy. The public repo now carries the
standing gate: `QA-GATE.md` + `qa_check.py` (PASS at ship time).

## Root cause (one defect behind most of the audit)

`index.html`'s hero `<section>` was never closed where it should have
been; its `</section>` sat inside card 21 (Yang Mun), between the stills
and the deep-breakdown drawer. Browsers therefore closed `#board` at that
point. Everything after it — the Most Viral leaderboard (itself unclosed
and interleaved inside card 21) and cards 22–28 — fell outside `#board`,
outside every view filter, tier counter and search index that operates on
`#board` children. That single defect explains, mechanically:

- "AI Personas renders 1 card" and the tier header printing "1 accounts"
  (the Round-2 counter only ever saw card 21 inside `#board`).
- "Clicking #22–#28 renders nothing" (anchors resolved to elements the
  view JS did not manage).
- Yang Mun's drawer appearing to contain one paragraph (the drawer was
  split by the stray `</section>` and the leaderboard block).
- The audit's low rendered-card counts.

Fix: hero section closed before `#board`; leaderboard extracted, closed,
and placed before `#board` as a standalone block; `index.html` is now
fully tag-balanced (parser-verified, zero unmatched closes). Rendered
result, verified live: 28/28 cards inside `#board`, AI tier header reads
"8 accounts", all 96 More rows inside `#more` (one F row, Eating Healthy
Today, was stranded inside `#tablewrap` behind the accounts table; it
also carried a stray extra `</div>` — both fixed). More category headers
now print their own counts (cards + rows per category), so no category
chip is an orphan. One More row (Dr. Shawn Baker) carried three
conflicting follower lines jammed together with stray closes; restructured
to one primary line plus a "conflicting counts also recorded, both kept"
line, per archive rule 4 (never averaged, never silently deleted).

## Verified content defects — fixed

- **Card 19 cross-wire:** not reproducible on current main — card, board,
  video (19.mp4) and transcript all describe the raw-eggs post and its
  1.18M views; the string "Eat Garlic Every Day?" exists nowhere in the
  repo. The QA gate now cross-checks card↔board agreement mechanically,
  so a future cross-wire fails the release instead of reaching a reader.
- **Cards 12 / 13 / 02 silent swaps:** confirmed in substance — the
  playable card video (One Chip Challenge; stomach-acid reaction;
  shredded-cheese) differed from the most-viral post named in the metric
  line and storyboarded (Stitches 255.9M; Skin Grafts 85.1M; Pickle
  canning 1.3M+), with no note. Each card now carries a visible
  "two posts, not one" note naming both posts and which one the views
  belong to (the Board 15 / Yuka pattern).
- **Board 11 (Foodie Fun):** Technique/Continuity were overhead-master
  boilerplate contradicted by all four panels (frontal MS/CU AI
  talking-food characters). Rewritten from the panels: frontal character
  master, one kitchen, one frontal axis.
- **Boards 17 / 20 still-vs-text:** all 12 stills opened and read by
  Muse. Board 17: panel 2 is a serene smiling woman, not "grimacing and
  recoiling"; panel 3 is a toilet-bowl POV gag shot, not Bowring at her
  desk; panel 5 is standing gestured presentation, not seated desk
  staging; panel 6's still is the sunrise half of a two-insert beat.
  Board 20: panels 4 and 5 are glowing-brain profile stills, not a
  heart/vessel map, red-cell interior, or immune cells. ACTION/STAGING
  rewritten from the stills, each correction dated and the superseded
  wording named inside the new text. Board 17's Technique line updated
  to include the stock/gag cutaway class.
- **Transcription / biochemistry (Board 9 + all files):** "irritable
  gall syndrome" → irritable bowel syndrome; "organic polysulfites" →
  polysulfides; "bleeding ginger" → bleeding danger; and the V4-6 note's
  claimed normalisation was completed in fact — the board transcript
  still carried allion / alliumase / alienase, now alliin / alliinase
  everywhere (transcripts.json, tiers.json, word-align.json,
  claims-cta.json, boards.json, both HTML files). Board 9's
  `transcript_normalisation` field now lists every correction, including
  the three the first pass missed. Banned strings are in the QA gate.

## Methodological flaws — fixed

- **BPM / beat-cut quarantine:** Boards 18 and 20's Full signature
  drawers were inspected as instructed. Their data already carried the
  full-mix caveat, but the renderer still printed the BPM value and
  alignment % as a Sound measurement — drawer laundering, as charged.
  Front-facing copy now reads "BPM n/d — QUARANTINED" and "beat-cut
  alignment n/d — QUARANTINED" in every signature, the Patterns section,
  and the framework prose (the 89.1–184.6 range, Yuka 66.7%, Smart Food
  60.0%, Parrish 12.5% figures are withdrawn as patterns); the
  sound-tier cut-to-beat figures are quarantined with them. Raw values
  remain in boards.json under an explicit `status: QUARANTINED` label.
  Unquarantine condition: a music stem separation that passes
  feasibility — music provenance is still n/d on 113/113 panels.
- **Corpus split:** the pooled panel mean (20.9 s) is withdrawn in the
  Patterns text and replaced with the split, recomputed from
  boards.json panel timecodes: short-form (≤60 s; 14 boards, 75 panels)
  mean 7.7 s / median 6.0 s; long-form & uncut beat boards (>60 s;
  5 boards, 38 panels) mean 46.9 s / median 41.0 s, with the Carvalho
  (87.3 s panels vs 7.79 s detected beats) and A Little Bit Yummy
  (45.9 s panels inside one 367 s take) examples stated.
- **Recipes:** U7 Skeleton Escalation (Helix²) and U8 Single-Shot
  Persona (Yang Mun) moved out of "Make them exactly" into a labelled
  "Not recipes yet — unboarded exemplars" section; the section summary
  now reads "7 boarded formats + 2 unboarded exemplars", and the intro
  states the n=1-per-archetype limit and that no element is tested or
  survival-tested (the recipe-honesty tiering, now in the recipe
  section's own text, not only fine print).
- **Missing levers:** view counts n/d on 7 boards, per-board comment
  counts n/d, and music provenance 0/113 were already logged as n/d
  with reasons in the signatures; the Patterns section now states the
  music-provenance hole (0/113) at top level alongside the quarantine,
  so no reader can mistake the corpus for evidence about trending audio.

## Domain fit — fixed

- **Cross-Domain Craft Benchmark tags** now appear on the hero headline
  itself, on cards 04 / 12 / 13 / 16, on the leaderboard rows for
  Brownies / Stitches / Skin Grafts, and at the head of Boards 4 / 12 /
  13 / 16 ("Its view count is a craft ceiling, not a food-health
  benchmark").
- **Claim accuracy across all health posts:** a controlled-vocabulary
  tag (Evidence-aligned / Overstated / Unsourced / Misleading /
  No health claim) with a one-line basis now sits on all 28 cards and
  at the head of all 19 boards (`claim_accuracy` in boards.json),
  extending the V4-10 scientific-status coding beyond the 4 garlic
  boards. The board-head line and the signature both state explicitly
  that V4-10 scores measure presentation quality, NOT scientific
  correctness. Headline cases: Inside Human Lab — Misleading (JAMA 0/4,
  zero sources); FoodActions — Unsourced (unnamed −11.2 mmHg trial
  chart); Yang Mun — Misleading (borrowed "lived to 102" authority);
  Carvalho / Food Science Babe / A Little Bit Yummy / MassSpec / Yuka —
  Evidence-aligned.

## Verification (publisher's own eyes, per QA-GATE F1)

- `qa_check.py`: PASS (structure, inventory counts, swap notes,
  quarantine, recipes, tags, banned strings, corrected boards).
- Local rendered DOM: 28 cards in `#board`; AI header "8 accounts";
  96/96 More rows in `#more`; boards.html renders 19 boards, 0
  "undefined", 19 claim-accuracy lines, 4 cross-domain board tags.
- Live after deploy (commit fb84c36): same counts on
  foundrybell.github.io; screenshot read of the AI section showing
  cards 21–28 with deep-breakdown drawers and claim tags; live boards
  crawl showing the corpus-split Patterns text.

## Standing gate

`QA-GATE.md` (public repo) is the tightened QA checklist the audit asked
for: A structure & inventory, B card↔board↔video agreement, C metrics
discipline, D recipes, E domain & claim accuracy, F release — each item
machine-checked by `qa_check.py` where a machine can check it, and a
release that fails any item does not ship.
