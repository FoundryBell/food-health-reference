# Deconstruction framework v3 — the 30-proposal integration (2026-12-06)

Method: Yogi supplied the full 30-proposal framework (Proposals 11–30 in the supplied text,
referencing 1–10 from the earlier strata) with the order: integrate all of it explicitly and
granularly, work continuously for 12 hours, personally. This file records what was integrated,
where, and by what instrument or rule. The integration ledger (same folder) tracks the phases.

## What the framework adds (its own diagnosis, kept)
The storyboard framework could describe what a post IS but not why a formal choice works,
under what platform conditions, for which audience, and with what decay curve. The 30
proposals add seven strata: I Image track (P11 scale taxonomy + distributions + vertical
exception; P12 transition taxonomy beyond cut/dissolve — correspondence + cognitive function;
P13 text typography, reading time, safe-zone geometry) · II Sound track (P14 BPM/structural
fit/sonic branding; P15 synthetic voice as a formal variable) · III Platform layer (P16
completion rate as master variable; P17 loop engineering measured; P18 trend lifecycle and
the 72-hour horizon) · IV (P19 AI provenance + C2PA; P20 accessibility/caption layer; P21
cross-platform differentiation) · V Attention & cognition (P22 hook + pattern-interrupt
taxonomy; P23 information density + dual cognitive pathway) · VI Search (P24 four-layer SEO
stack; P25 Creative Center trend state) · VII Audience & culture (P26 comment sentiment +
engagement–sentiment gap; P27 Hofstede/Hall cultural variation; P28 duet/stitch remix
mechanics; P29 thumbnail/cover analysis) · P30 the unified 17-section format-recipe schema.
Sources as supplied in the framework text (Salt/Cinemetrics; FRAPA; J-STAGE and MPI
transition studies; Scientific Reports speed-watching studies; Emplifi loop study; TikTok
newsroom C2PA; Publicis/TikTok 72-hour horizon; the Engagement–Sentiment Gap study) — full
URLs are recorded in the framework text itself, held with this file's programme records.

## Phase 1 integration (2026-12-06 evening, computed, live on boards.html)
Every board in boards.json now carries a `signature` object:
- P11: per-scale ASL (mean duration per Salt scale) + top scale transitions (Markov pairs).
- P12: transition mechanical mix + correspondence (high/low) + cognitive function
  (continuity/elision/fluency-reset/terminal), coded by rule: CONT and in-scene CUT = high/
  continuity; JUMP CUT = high/fluency-reset; DISS = low/elision; END = terminal.
- P1B loudness (pulled forward from Phase 2): LUFS-I + LRA via ffmpeg loudnorm analysis.
  Board range: −12.1 LUFS (Zack) to −26.0 LUFS (Perez) — a 14 LU spread the platforms will
  normalise very differently.
- P17: loop metrics — first vs last frame global SSIM + mean CIEDE2000 (own numpy
  implementation). Perez 0.943 (locked shot returns to itself), ALBY 0.881; all others < 0.65:
  no other boarded post is visually looped, whatever its other virtues.
- P22: hook trigger class per board (from the verified viewing record) + time-to-first
  interrupt from ffmpeg scene timestamps (Smart Food 0.17s, Foodie Fun 0.13s, FoodActions
  39.5s, FSB 32.9s) + interrupt density per 10s.
- P23: information-density proxy (speech words/s + text events/s + detected changes/s),
  dual-channel share (% shots where speech and text both carry content), channel-conflict
  flag (Perez = conflict by design: captions carry the tree, speech carries the talk),
  dual-pathway class by stated thresholds (Bowring, FSB, Foodie Fun = overload-prone).
- P29: poster colourfulness (Hasler–Süsstrunk) + edge density.
- P15/P19/P20/P21/P28 coded layer: voice provenance per board (human / TTS / none, engine
  n/d — never guessed), provenance class (human-captured / AI-generated / hybrid), C2PA
  recorded as absent in board copies (re-encodes; originals not inspectable from here),
  accessibility tier by rule, platform tag + completion-design class, remix class
  (Gartner = reaction/PiP; all others original).
- P14 BPM: field present, value "pending (Phase 2, librosa)" — librosa is not installed;
  no substitute metric invented.

## Phases 2–4
Tracked in deconstruction-integration-ledger-2026-12-06.md; a scheduled run every ~2 hours
advances them for 12 hours from 2026-12-06 22:30 CT and reports to the originating chat.

## Addendum — careful re-read (2026-12-06 22:40)
Three corrections of emphasis the re-read forced:
1. The framework's core demand is CAUSAL, not descriptive: each measured parameter must
   carry its predicted effect and the conditions (platform, audience, decay) under which
   it holds. Phase 1's signatures are the instrument layer; the predicted-effect layer is
   now an explicit ledger block (Phase 3).
2. P30 s.1 temporal signature requires distributional shape (CV, lognormal sigma,
   first-sixth ratio), not just ASL/MSL — now computed (see ledger).
3. P30's 17 sections, enumerated: 1 Temporal, 2 Scale, 3 Transition, 4 Sonic, 5 Text,
   6 Motion, 7 Hook, 8 Cognitive, 9 Platform, 10 Discoverability, 11 Provenance,
   12 Accessibility, 13 Audience, 14 Cultural, 15 Remix, 16 Lifecycle, 17 Outcome.
   A recipe is complete only when all 17 sections exist (values may be n/d with reasons).
