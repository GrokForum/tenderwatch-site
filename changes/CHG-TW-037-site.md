# CHG-TW-037: Site checks and exclusion of repository files from Pages

- **Repository**: GrokForum/tenderwatch-site
- **Environment**: DEV
- **Branch**: `dev/CHG-TW-037-site-ci-and-pages-exclusions`
- **Pre-change SHA**: `62a394044c9d56338761e47c6535d27429be80cd`

## Goal

Add a read-only check for pull requests, assign ownership of repository automation files, and stop serving repository documentation and licence files through GitHub Pages while retaining those files in the repository.

## Files

- `.github/CODEOWNERS`: assigns `/.github/` to `@GrokForum`.
- `.github/workflows/pr-check.yml`: runs the job `pr-check / build-and-test` on pull requests to `main` and manually. It uses a fresh checkout, rejects environment files, unpublished drafts, private evidence and other files that must not be committed, installs hash-pinned dependencies, builds and runs tests. Actions are pinned to commit SHAs, checkout does not persist credentials, permissions are limited to reading contents, the job has a timeout, and a newer run cancels an older run for the same pull request. It never deploys or uploads artifacts.
- `.github/requirements-ci.txt`: the same hash-pinned test dependencies used by `GrokForum/tenderwatch-sa`.
- `_config.yml`: adds `LICENSE`, `LICENSE-DATA`, `COMMERCIAL.md` and `README.md` to the exclusions, retaining `tests/` and `changes/`.
- `tests/test_pr_check.py`: tests the workflow, local-only file checks, exclusions and manifest integrity.
- `changes/CHG-TW-037-site.md`: this change record.

## What stays

All existing files remain in the repository. Generated pages, data, the manifest, `CNAME`, `robots.txt` and draft and indexing controls are unchanged. The ten shared privacy rules remain unchanged. Licence files and change records remain readable in the public repository. Existing Git history is not rewritten.

## Commit identity and merging

Every new commit, including squash commits, uses `GrokForum <319833888+GrokForum@users.noreply.github.com>` for both author and committer, set per command or per repository.

GitHub's own merge, including `gh pr merge --squash --match-head-commit`, records GitHub as the committer. After approval of the exact head, merge `GrokForum/tenderwatch-sa` before `GrokForum/tenderwatch-site`, using this procedure in a separate clean checkout:

1. Read the pull request head and confirm it equals the approved full SHA. Fetch `main` and that head. Confirm that `main` equals the pre-change SHA above; if either differs, stop.
2. Checkout the current `main` in detached state and run `git merge --squash <approved head>`.
3. Create the commit with `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME` and `GIT_COMMITTER_EMAIL` set to the identity above, with a neutral title and body.
4. Confirm that the resulting tree equals the approved head's tree and that its only parent is the current `main`. Confirm both identity fields.
5. Fast-forward push that squash commit to `https://github.com/GrokForum/tenderwatch-site.git` without force. A concurrent change to `main` causes a non-fast-forward push to fail. Verify the resulting commit and its identity afterwards.

A direct push can conflict with required status checks or a rule requiring pull requests, because the new squash commit itself has not run the required check. If protection blocks this push, stop without bypassing protection until the merge method or protection setting is resolved.

## Repository protection

This change does not alter repository settings. Before this change, `main` has no classic branch protection and no rulesets; the default workflow token is read-only; workflow approval for outside contributors is set to `first_time_contributors`.

The following settings are to be applied separately after this change is merged and `pr-check / build-and-test` has succeeded on `main`:

- Require `pr-check / build-and-test` as a status check on `main`.
- Block force pushes and deletion on `main`.
- Protect `.github/` through `CODEOWNERS`, with administrator bypass through pull requests only, and without a required approving review that would prevent the single `GrokForum` account from merging.
- Require approval before running workflows from all external contributors and fork pull requests (`all_external_contributors`), and keep the default workflow token read-only.

Only settings actually applied and verified through the GitHub API should be recorded as active in a subsequent change record. Verify that a normal merge still works afterwards. The existing publisher, currently disabled, writes generated files directly to `main`; resolve how those writes satisfy the required check before enabling publishing.

## Verification

Run the full test suite, a clean-checkout build and the data-quality gate. Build with Jekyll and confirm that all excluded files are absent from the output while the public pages remain. Confirm that a dry run leaves the site repository unchanged. After an approved merge, confirm that the website returns 404 for the four excluded files and 200 for the home page.

## Rollback

Revert this change with a forward commit. If `pr-check / build-and-test` is a required status check, remove or replace that requirement before reverting the workflow. The pre-change commit `62a394044c9d56338761e47c6535d27429be80cd` remains the reference state. No data migration is involved.
