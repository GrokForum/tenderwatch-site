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
