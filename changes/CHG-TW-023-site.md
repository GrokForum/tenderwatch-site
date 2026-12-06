# CHG-TW-023 — Site-wide data-refresh health line (published tree)

**Status:** DRAFT (branch `rfc/CHG-TW-023-health-line`; merge and deploy gated)
**Environment:** DEV — public site repository, cut from `origin/main` at `664bb17b45b3ecc5671d596982e50cb0a4b6efbd`. The data-refresh stamp is midnight SAST on the register's eTenders retrieval date `2026-10-19`, not a deploy clock. The generator in GrokForum/tenderwatch-sa `CHG-TW-023` at `7eef54b5cf4ab120a003bceb004ccac4580f4529` emits the same line. Merge and deploy stay gated until a named owner GO.
**Pre-change SHA:** `664bb17b45b3ecc5671d596982e50cb0a4b6efbd`.
**Date:** 5 Dec 2026 (Africa/Johannesburg)

Rollback is git. The live site is unchanged until a named deploy GO.

## Goal

Carry the CHG-TW-023 health line in this published tree. Expected cadence is nightly, so the current retrieval date will show as stale until a real data refresh lands. A later publish must leave `changes/` in place (publish copies managed files only and must not delete `changes/`).

## What stays

Indexing off. CNAME untouched. No new tracker. Register rows and masks unchanged.

## Sign-off

Merge and deploy each need a named owner GO on a reviewed head.

## Follow-up (6 Dec 2026)

Owner ruling: leave the health-line script for now if use stays limited. Visitor-facing wording is: one self-hosted script that only shows how fresh the page is; it makes no network calls and sets no cookies or storage; the date shows without it. Tests in this repository fail if those limits do not hold. A later RFC will describe a server-side heartbeat that can retire the script.


## Follow-up (6 Dec 2026, wording typo)

The privacy sentence had a double period after "without it". It now uses a single period. Tests fail if the typo returns.

## Follow-up (6 Dec 2026, script pin)

Tests now pin the sha256 of `health-line.js` (`13b0de885e0c6d225c07789da19987e960b9334fb62203344ffebf167d85c7e4`) so any change to the script fails the tests.
GitHub Pages runs Jekyll on this repository (no `.nojekyll`). `_config.yml` excludes `tests/` from the served site. Tests also require each `<time>` stamp to be non-empty.
