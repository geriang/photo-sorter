# Sprint 1

## Status
Status: approved

## Goal
Add quality and metadata signals to `scan` (US-2) and add an automatic check that no private data is tracked by git (US-25), as a test of the delivery flow with one story that needs a design and one that does not.

## Stories
1. US-2: Record quality signals and metadata (Must, design needed: yes)
2. US-25: Keep private data out of git (Should enabler, design needed: no)

The two stories are independent and each is its own branch and pull request. They can be done in either order.

## Exit condition
The sprint is complete when all of these are true:
- Both branches (`agent/us-2-quality-signals-metadata`, `agent/us-25-keep-private-data-out-of-git`) have a pull request merged into `main`.
- On `main`, `PYTHONPATH=src python3 -m pytest -q` shows 0 failed and no test removed or skipped.
- Every acceptance criterion in both story files is met, with evidence in the PR, except the ones marked Manual (user): US-2 AC-10.
- US-2: the migration test (old-schema database with its six result columns intact) and the originals-unchanged test pass.
- US-25: the check passes on the real repo and fails on the temp repo with a force-added private file.
- The review must check: no real photo or private data in either diff; only the files each story needs changed; every claim in the PRs was run.

The manual check for US-2 AC-10 (about 30 real photos) does not block the exit condition, but it must be recorded as done or not done in the retrospective.

## Out of scope
- Everything in the Out of scope sections of the two story files.
- Immich, watch mode and faces work (excluded by the owner's choice of stories).
- Duplicate detection (US-3), scoring (US-6), the VLM client and benchmark (US-4, US-5), and any UI.
- Setting any Status to approved. Only the user does that.

## Risks
- This sprint has no Must story with design "no". US-25 is a Should enabler, which departs from the owner's "two Must stories" preference. It is recorded here and in the backlog assumptions.
- US-2 adds OpenCV, a heavy dependency. It may not install in every test environment, so tests may need a separate dependency install path.
- US-2 changes the database schema. A bad migration could lose existing results. AC-6 and AC-7 guard it, and the owner should back up `data/db/` before running on the real library.
- The architecture is still a draft and the ADRs are proposed. A change to ADR-2 would affect US-2.
- Exact blur, brightness and source rules are for the design to define. If the design cannot define them from the story, ask the owner.

## Carried-over stories
None. This is the first sprint. US-1 (merge PR #2) is done and is not carried.

## Retrospective notes
(empty until the sprint review)
