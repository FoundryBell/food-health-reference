# Deconstruction integration ledger — 30-proposal framework (opened 2026-12-06, 22:30 CT)

Yogi's order: integrate the full 30-proposal deconstruction framework explicitly and
granularly; work continuously for 12 hours; do it personally, no delegation.
Programme: Phase 1 ran in the opening session (all nine blocks checked, 2026-12-06 evening); a scheduled run every ~2 hours advances
the next phase block, verifies on the live site, files evidence, and reports to the
originating chat. Each run: read this ledger, take the FIRST unchecked block, finish it,
check it off with a dated note, commit both repos.

Discipline (unchanged): replace adjectives with instruments; n/d over invention; pipeline
and provenance claims only from the files themselves or the makers' own documentation;
every live change screenshot-verified by Muse personally before it is reported.

## Phase 1 — pure computation (opening session, 2026-12-06 evening)
- [x] P11 scale signature: per-scale ASL + scale transition matrix (top transitions) per board
- [x] P12 transition coding: mechanical mix + correspondence (high/low) + cognitive function
      (continuity / elision / fluency-reset / terminal) by stated rules
- [x] P23 information density: words/s + text events + detected changes (density proxy),
      dual-channel share, channel-conflict flag (Perez coded conflict by design), pathway class
- [x] P29 cover metrics: poster colorfulness (Hasler–Süsstrunk) + edge density
- [x] P17 loop metrics: first/last frame global SSIM + mean ΔE2000 (own implementation), loop class
- [x] P22 hook: trigger class per board (from the verified record), time-to-first-interrupt
      (ffmpeg scene timestamps), interrupt density per 10s
- [x] P15/P19/P20/P21/P28 coded layer: voice provenance, provenance class + C2PA note,
      accessibility tier by rule, platform tag + completion-design class, remix class
- [x] Render: boards.html header gains a Signature block per board; Standard section gains
      the 30-proposal integration map
- [x] File: deconstruction standard v3 addendum (this framework, citations as supplied)

## Phase 2 — standard library passes (scheduled runs)
- [x] P1B/1C loudness done in Phase 1 via ffmpeg loudnorm (LUFS-I + LRA per board) — verify
      values render; add platform-normalisation note (YouTube ≈ −14 LUFS, TikTok ≈ −15)
      — DONE 2026-12-06 23:06 run: re-measured with ffmpeg loudnorm on the board copies;
      sampled boards match stored values exactly (Perez −25.95 LUFS-I / LRA 3.1 LU on 07.mp4;
      Parrish −19.25 / 16.6 on 16.mp4; Zack −12.07 / 2.0 and Gartner −20.06 / 1.3 on the
      vertical board copies 12v/13v — the plain 12.mp4 reads −12.31 / 2.7, so the stored
      values provably came from the board copies). Values render in each board's Full
      signature Sound line (live-verified by screenshot this run). Added
      signature.platform_normalisation to all 19 boards (Δ = target − LUFS-I): YouTube Δ
      range −1.93 dB (Zack, loudest) to +11.95 dB (Perez, quietest); only 3/19 boards are
      louder than −14 (Zack −1.93, Yuka −0.65, AnatomyBite −0.15); TikTok Δ = YouTube Δ − 1
      throughout. Note + per-board Δ now render on boards.html.
- [x] P14A BPM: install librosa into a dedicated venv; BPM + BPM bucket + beat-cut alignment
      (% detected cuts within ±2 frames of a beat) per board; fill signature.bpm
      — DONE 2026-12-06 23:36 run: librosa 1.0.1 in ~/workspace/tools/librosa-venv;
      script ~/workspace/tools/bpm_pass.py; full report
      reports/deconstruction-p14a-bpm-2026-12-06.md. All 19 boards measured on the
      board copies' full audio mix (stated caveat: speech+music, not an isolated stem).
      BPM range 89.1 (Parrish, slow) to 184.6 (IHL, fast); buckets 1 slow / 11 moderate /
      6 upbeat / 1 fast. Cuts re-derived with ffmpeg scene 0.35 (verified against stored
      interrupt metrics: Parrish 11.678s/16 cuts, Smart Food 0.166s/5, Carvalho 111 vs
      110.9 implied). Alignment: Yuka 66.7% (2/3), Smart Food 60.0% (3/5), IHL and
      MassSpec 50.0%, Parrish lowest 12.5% (2/16); n/d on Zack/InsideBody/Perez
      (0 cuts detected — matches their null first-interrupt). signature.bpm is now an
      object (value/bucket/alignment/counts/instrument) and renders in the Sound line
      on boards.html, screenshot-verified live this run.
- [x] P8 colour: panel-level ΔE2000 drift log for the AI boards (object/character drift,
      Proposal from the Standard's own gap list) — per-board drift summary into signature
      — DONE 2026-12-07 00:06 run: script ~/workspace/tools/color_drift_pass.py
      (whisper-venv numpy+PIL); full report
      reports/deconstruction-p8-colour-drift-2026-12-07.md. Scope = the 9 boards whose
      provenance is not purely human-captured (7 AI-generated + Zack AI-assisted CGI +
      Gartner hybrid); all 19 measured, human boards are the comparison set. Per panel:
      mean sRGB → CIELAB (D65); CIEDE2000 between consecutive panel means.
      signature.color_drift now on all 9 AI boards (mean/max/first→last/cumulative +
      full step log + instrument + limit) and renders on boards.html (screenshot-verified
      live this run). AI-board mean consecutive ΔE2000: AnatomyBite lowest 12.12
      (moderate), IYB Daily highest 26.37; mean of AI means 18.98, pure-AI subset 20.04,
      human comparison 11.26 — BUT overlap is wide (human Carvalho 32.18 exceeds every
      AI board; human ALBY 0.73 is the floor), so the log is scene-inclusive global
      colour and does NOT prove object/character drift: object_character_drift ships as
      n/d in every signature (no object/face tracking instrument in the local files).
- [ ] P17 loop: extend loop metrics to all 46 videos (not only the 19 boarded)

## Phase 3 — annotation-protocol passes (scheduled runs)
- [ ] P13 typography: per-board text-event coding from frames (word count, reveal mode,
      line count, karaoke vs static) for the flagship boards first, then all 19
- [ ] P2/P3 motion + jump-cut: camera-primitive coding review against CameraBench-style
      primitives for flagship boards; jump-cut sub-typing where present
- [ ] P19/P20 deepen: synthetic-element inventory per AI board (shots/voice/music),
      accessibility tier review with speaker-ID and non-speech-info fields
- [ ] P22/P26 hooks + audience: hook survival read per board; comment-sentiment sampling
      ONLY where comments are publicly readable without login; otherwise n/d, stated

## Phase 4 — structural + outcome layer (scheduled runs)
- [ ] P30 unified schema: extend all nine recipes on boards.html to the 17-section schema,
      populated from signatures (n/d where a section has no instrument yet)
- [ ] P16/P18/P21/P24/P25/P27: completion-design targets per recipe; lifecycle fields
      (trend age/saturation as n/d-with-reason where no instrument exists); cross-platform
      parameter split where the same format exists on 2+ platforms; SEO keyword inventories
      from transcripts + on-screen text; cultural tags per board
- [ ] Final audit: every signature field on every board traced to an instrument or a stated
      rule; integration map updated to final state; closing report to Yogi; remove the
      12-hour job


## Careful re-read amendments (Yogi, 2026-12-06 22:37 — "Read what I wrote very carefully")
Re-reading the framework against Phase 1 caught the following. The programme cadence is
now every 30 minutes (Yogi's order, same message).
- [x] P4/P6 temporal shape (via P30 s.1): CV, lognormal sigma, first-sixth cut share on
      detected cuts — computed + rendered 2026-12-06 22:40. (Smart Food: 80% of cuts in the
      first sixth; Bowring sigma 2.6, Yuka 2.39 — extreme skew; Parrish/Gartner/Bowring/Yuka
      first-sixth share 0% — long first shots.)
- [ ] CAUSAL LAYER (the framework's stated core absence): every signature must gain a
      "predicted effect" reading — why the measured choice works, per the cited studies
      (e.g. P12: low-correspondence dissolve predicted preferred over low-correspondence cut;
      seamless jump cuts raise fluency). Measurements without predicted effects do not
      satisfy the framework. Add per-board predicted-effect lines in Phase 3, sourced.
- [ ] P11C vertical-axis position code: per board, where eyes/hands/text sit in the 9:16
      frame against safe-zone bands (top 180-220px UI zone, 80-100px side margins) — Phase 3.
- [ ] P13 full text coding: word count, reveal mode, line count, contrast, stroke presence,
      safe-zone violation flag + % frame under UI chrome — Phase 3 (flagship first).
- [ ] P14B structural fit: hook's musical section (intro/drop/chorus), sound provenance
      (original / licensed library / trending original sound), cross-domain spread flag —
      with the Phase 2 BPM pass.
- [ ] P17 completion: loop length (s) + predicted replay multiplier (1x/2x/3x+) — Phase 2.
- [ ] P23 upgrade: redundancy index proper = % shots where speech AND text AND visual
      action carry the SAME proposition (three-channel), plus working-memory load = count
      of concurrent channels carrying novel information — Phase 3 annotation.
- [ ] P29 cover coding: cover type, face presence, text concreteness, cover-text sentiment,
      grid/search safe-zone compliance — Phase 3.
- [ ] P16 method: recipe non-negotiables must be the parameters that SURVIVE across posts
      with different completion outcomes, not merely correlate with high views — Phase 4.
- [ ] P24/P26 specifics: hashtag tier mix (big/mid/niche), semantic density, search-intent
      class; comment-derived format signal (sequel / tutorial / rebuttal asks) — Phase 4.
- [ ] P30: the 17 schema sections are enumerated in the standard v3 addendum; recipes are
      not "extended" until all 17 exist per recipe (n/d allowed, absence is not) — Phase 4.

## Honest limits (recorded at opening)
- Retention curves (P10), Creative Center trend state (P25) and comment sentiment (P26)
  require platform-side data not in the local files; they ship as fields with n/d + reason
  unless a scheduled run finds a lawful public source. No invented values, ever.
- BPM ships in Phase 2 (librosa not installed at opening); until then signature.bpm reads
  "pending (Phase 2, librosa)".
