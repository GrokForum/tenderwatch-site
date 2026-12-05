# CHG-TW-022 — Move the licences to AGPL-3.0 (software) and CC BY-SA 4.0 (data and text)

**Status:** DRAFT. Pull request open for review. Not merged. Merge needs two plain PASS verdicts on the same head and the owner's GO.
**Environment:** DEV. Licence and documentation files only. Does not point at a production host, database, mailbox or DNS. Merging changes files that GitHub Pages serves at the site root (`/LICENSE`, `/LICENSE-DATA`, `/COMMERCIAL.md`, `/README.md`), so the merge needs the owner's GO on the exact head. No page, host, DNS, `CNAME` or `robots.txt` change.
**Pre-change SHA (rollback base):** `65f42fff504ef7452ff5e3d8a9504441098b0985` (`origin/main` when this change started, 5 Dec 2026, Africa/Johannesburg).
**Date:** 5 Dec 2026 (Africa/Johannesburg)
**Repo:** https://github.com/GrokForum/tenderwatch-site (publishes at https://tenderwatch.grokforum.site/, unchanged by this record).
**Owner decision:** 5 Dec 2026. The watcher repositories must be forkable. They move to the GNU Affero General Public License v3.0 for software and Creative Commons Attribution-ShareAlike 4.0 International for data and text. This replaces PolyForm Noncommercial License 1.0.0 (`LICENSE`) and CC BY-NC-SA 4.0 (`LICENSE-DATA`). `COMMERCIAL.md` stays and is reworded to offer a separate licence for closed or proprietary use outside the AGPL-3.0 and CC BY-SA terms. Contact: privacy@grokforum.site.
**Related:** Generator change: tenderwatch-sa CHG-TW-022 (same decision, same licence texts).

## Goal

Make the code and the project's own text forkable and reusable by anyone, including commercially, on the AGPL-3.0 and CC BY-SA 4.0 terms, with credit to grokforum.site, and show a recognised licence to anyone who forks. PolyForm Noncommercial is not a standard open-source licence, so GitHub showed "no licence detected" and forking was discouraged.

## Change

Files changed:

- `COMMERCIAL.md`
- `LICENSE`
- `LICENSE-DATA`
- `README.md`
- `changes/CHG-TW-022-site.md`

- `LICENSE`: the verbatim GNU AGPL-3.0 text from https://www.gnu.org/licenses/agpl-3.0.txt (sha256 `0d96a4ff68ad6d4b6f1f30f713b18d5184912ba8dd389f86aa7710db079abcb0`), with no header, so that GitHub's licence detection matches it.
- `LICENSE-DATA`: the existing project header (copyright, attribution, "Scope by path", official and third-party exclusions) updated to CC BY-SA 4.0, plus an "Earlier versions" section, followed by the verbatim CC BY-SA 4.0 legalcode from https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt (sha256 `28a9529c7d0bb4dc51f4bf5c116a3d16ef247a052f7591466768ddf563fd1cf5`).
- `COMMERCIAL.md`: reworded. Anyone may use, fork and redistribute on the open terms; anyone who wants closed or proprietary use outside them can ask for a separate written licence at privacy@grokforum.site. The earlier wording (free non-commercial use only, with a revenue share) is removed.
- `README.md`: the "Licence" section names AGPL-3.0 and CC BY-SA 4.0, adds the earlier-versions note, and carries the code path list that used to head `LICENSE` (the verbatim AGPL text cannot hold a header).

## Earlier versions

Copies already published under the earlier licences (PolyForm Noncommercial License 1.0.0 for software, CC BY-NC-SA 4.0 for data and text, in place from 30 Nov 2026) stay under the terms they were published under. The new licences apply to material published from the change onward. The statement is in `LICENSE-DATA` and `README.md`. It is not legal advice. Earlier checks of git history found no MIT or CC BY 4.0 file in this project's repositories.

## What stays

`index.html`, `404.html`, `method/`, `privacy/`, `register.csv`, `manifest.json`, `robots.txt` and `CNAME` are untouched: `robots.txt` stays `Disallow: /` and every page stays `noindex`.

## Supersedes

No earlier licence record exists in this repository to supersede.

## How success is proven

1. `cmp LICENSE` against the gnu.org text is byte-identical; the last 20,138 bytes of `LICENSE-DATA` equal the creativecommons.org legalcode text.
2. `git grep -i -E 'polyform|non-?commercial|NC-SA|revenue share'` finds no stale licence wording outside the verbatim `LICENSE` text, the change records, STATUS history rows and the earlier-versions wording. Mentions of other publishers' non-commercial terms in source registers are unrelated.
3. Repository tests pass from a clean export (counts in the pull request).
4. The review kit runs clean on the diff (output in the pull request).
5. After merge, `gh api repos/GrokForum/tenderwatch-site/license` reports AGPL-3.0. This cannot be proven before merge: GitHub detects the licence on the default branch only. The `LICENSE-DATA` header means CC BY-SA is shown as a second file, not the repository licence.

## Rollback

Git is the rollback. Revert the squash commit, or check out `65f42fff504ef7452ff5e3d8a9504441098b0985`. No data, host or setting is changed.

## Seen, not touched

This site repository has no `STATUS.md` and no change-record numbering; it uses the generator's id CHG-TW-022. The nightly publish copies only its managed files and does not remove `changes/`.

Third-party code and data: no vendored third-party code under a licence that conflicts with AGPL-3.0 was found in the tracked tree. Python dependencies are used, not redistributed. Official and third-party source material keeps its own terms and is not relicensed.

**Result:** PENDING. SUCCEEDED or FAILED is written here after review and merge.
