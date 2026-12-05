# AGENTS.md — editing protocol for this archive

This archive is edited by multiple people and AI agents. These rules keep it trustworthy.

1. **One canonical place.** This repo is the archive. Do not copy its contents into the `ingredient-lookup` repo or any app build, and do not bring app code or product-database files in here.
2. **Branch + pull request.** Never commit research changes straight to `main`. Work on a branch, open a PR, and let the diff be reviewed. Small typo fixes are the only exception.
3. **Reports are the source of truth.** `data/*.csv` files are indexes extracted from the reports. When a CSV row and a report disagree, the report wins — fix the CSV.
4. **Follower counts are dated snapshots.** Never update a count without adding its new date and source. Never delete the old count silently — note the change. Never average conflicting aggregator counts; record both.
5. **Claimed vs verified credentials stay separate.** Never merge a credential an account claims into the verified field. Verification needs a primary source (the person's own institution, licensing board, or university page).
6. **No silent detail loss.** When adding a new sweep, add the full report file first, then extend the CSV index. Summaries never replace the full text.
7. **Health claims are reported, not endorsed.** Catalogue what accounts claim; do not restate a claim as fact unless it was checked against primary literature and the check is cited.
8. **New reports** go in `reports/` named `<topic>-<YYYY-MM-DD>.md`, with the research date and method stated at the top of the file, and get a line in `README.md` under "What is in it" in the same PR.
