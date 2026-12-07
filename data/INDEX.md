# Data — what each file holds

Ten CSVs. The reports are the source of truth; these are finding aids and machine-readable extracts.

- `accounts-index.csv` — account tables extracted from the reports (74 rows): name, section, details as reported, source report.
- `accounts-expansion-index.csv` — the expansion accounts: handle, platform, A–F category, language, dated follower snapshot, most viral post.
- `apps-index.csv` — apps report tables (30 rows).
- `field-guide-index.csv` — the Field Guide's named accounts (28 rows: 11 to open first + 17 non-English experts, with region and description).
- `most-viral-index.csv` — per boarded account: board pick vs most viral post, views/likes, metric source, check date, placement reason.
- `top5-index.csv` — top 5 posts per account: title, platform, URL, views, likes, date, duration, format category, metric source.
- `url-audit-per-report.csv` — URL counts per report (companion to reports/url-and-coverage-audit-2026-12-07.md).
- `url-master-index.csv` — every URL in the corpus, deduplicated, with its citing reports.
- `url-status-register-2026-12-07.csv` — every cited URL live-checked: status, final URL, citing source. Readable version: reports/url-status-register-2026-12-07.md.
- `viral-operational-rules-index.csv` — the Viral Operational Database's 52 coded rules, machine-readable.
