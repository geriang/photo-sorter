# US-25: Keep private data out of git

## Status
Status: approved

## Story
As the library owner, I want an automatic check that nothing private is tracked by git, so that my thumbnails, labels, model output, manifests and settings never end up in the repository by accident.

## Requirements
- Technical enabler. No functional requirement. It is demanded by BR-8 (no private photos or personal data in the repository) and NFR-8 (0 files under `data/` or `output/` tracked by git).
- NFR-9 (`main` stays green)

## Acceptance criteria
- **AC-1** (NFR-8) Given the repository, when the check runs, then it lists the files git tracks and passes only if no tracked path is under `data/` or `output/`, except `.gitkeep` placeholder files. Verify with `PYTHONPATH=src python3 -m pytest -q` (the new test passes on the current `main`).
- **AC-2** (NFR-8) Given a temporary git repository with a copy of the project's `.gitignore` and a new file at `data/db/photos.db`, `output/Sorted/x.jpg` or `config/config.toml`, when the check asks git whether that path is ignored, then it is ignored. Verify with a pytest test using a temp repo (no change to the real repo).
- **AC-3** (BR-8) Given a temporary repo where a file at `data/thumbnails/a.jpg` is force-added, when the check runs against that repo, then it fails and names the file. Verify with a pytest test (proves the check can fail).
- **AC-4** (BR-8) Given the test fixtures folder, when the check runs, then every tracked file under `tests/fixtures/` is either a `.gitkeep` or listed in a short allow-list in the test, and the test says that fixtures must be generated. Verify with a pytest test.
- **AC-5** (NFR-9) Given the change is complete, when the full test suite runs, then 0 tests fail and no existing test is deleted or skipped. Verify with `PYTHONPATH=src python3 -m pytest -q`.
- **AC-6** (BR-8) Given the change, when `git diff origin/main...HEAD --stat` is read, then it shows only test files, and at most a doc line. It must not add a real photo or personal data. Verify by reading the diff.

## Out of scope
- Scanning file contents for secrets or personal data.
- Changing the `.gitignore` rules, unless a rule is proven missing by AC-2. If so, add only that rule and say so in the PR.
- Server-side or CI hooks (there is no CI yet) and pre-commit hooks.
- Any Immich, VLM, faces or UI change.

## Dependencies
- US-1 (merged: PR #2 is on `main` as `e78faff`).

## Design needed
No. It is one small test inside the existing `tests/` structure and adds no component, interface, data model or pattern.

## Branch name
`agent/us-25-keep-private-data-out-of-git`

## Notes
- Current `.gitignore` ignores `data/*`, `output/*` (keeping `.gitkeep` files) and `config/config.toml`. The test checks that this holds, it does not replace it.
- Test must run `git` only inside a temp repo or read-only on the real one (`git ls-files`). It must not change the real repo or its config.
- Skip with a clear message, not a failure, if the project is run from a copy that is not a git repository.
- This is a Should enabler, chosen for the "design no" slot because no Must story with design no can start yet. This was agreed with the owner.
