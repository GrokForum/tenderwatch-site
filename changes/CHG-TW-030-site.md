# CHG-TW-030-site — Stop publishing the change records; link the change register from the footer

**Status:** DRAFT. Pull request open for review. Not merged. Merge needs two plain PASS verdicts on the same head and the owner's GO.
**Environment:** DEV. Site configuration and footer only.
**Pre-change SHA (rollback base):** `901e1401cbefeb9585e3fc2383db8bd22d497644` (`origin/main` when this change started, 15 Dec 2026, Africa/Johannesburg).
**Date:** 15 Dec 2026 (Africa/Johannesburg)
**Repo:** https://github.com/GrokForum/tenderwatch-site
**Owner request:** Exclude `changes/` from the published site for site efficiency. The change control register must stay somewhere public so it can be audited independently. The register is kept in this public repository, under `changes/`.

## Goal

Stop serving the change records from the website, while keeping every record in the repository and giving visitors a clear way to reach them.

## Change

Files changed:

- `_config.yml`: adds `changes/` to the Jekyll `exclude` list, next to `tests/`.
- `404.html`, `index.html`, `method/index.html`, `method/registration-numbers/index.html`, `privacy/index.html`: the footer line that already holds the project links gains one small "Change register" link to https://github.com/GrokForum/tenderwatch-site/tree/main/changes
- `changes/CHG-TW-030-site.md`: this record.

## What stays

Every file under `changes/` stays in the repository and in its history. Nothing under `changes/` is deleted or rewritten. `LICENSE`, `LICENSE-DATA`, `COMMERCIAL.md`, `README.md`, data, tests, indexing and `robots.txt` are untouched. Indexing stays off: `robots.txt` keeps `Disallow: /` and pages keep `noindex`.

## How success is proven

1. `_config.yml` lists `changes/` under `exclude`.
2. Each of the five pages has one "Change register" footer link to the `changes/` folder on GitHub.
3. After the next Pages deploy, the change record URLs under `/changes/` on the site no longer return the record, and the folder stays readable on GitHub.
4. The site tests pass, and the review kit runs clean on the diff.

## Rollback

Git is the rollback. Leave the branch unmerged, or revert the squash commit, or check out `901e1401cbefeb9585e3fc2383db8bd22d497644`. Removing `changes/` from `exclude` publishes the records again on the next Pages deploy.
