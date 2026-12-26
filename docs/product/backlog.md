# Backlog: Photo Sorter

## Status
Status: approved

Based on `docs/requirements/requirements.md` (approved) and `docs/architecture/architecture.md` (approved). ADRs 1 to 6 are accepted.

## Release goal
**MVP (first useful release):** the owner can scan a folder, get a Keep, Maybe or Toss value with a readable reason for every photo from default (hand-weighted) scoring, preview the result with a dry run, apply it as copies only, and undo it. Originals stay byte-identical. The existing Immich people export is merged first.

MVP stories: US-1, US-2, US-3, US-6, US-7, US-8. The VLM benchmark (US-4, US-5) is scheduled early to settle the biggest risk (NFR-1), but it is not part of the MVP.

Release 2 adds the VLM pass, events, faces and the review UI. Release 3 adds the taste model, review grid, quarantine, feedback loop and library features.

## Backlog

Priority: Must = needed for the MVP or a Must requirement. Should and Could follow the requirements file. Size: S, M, L (L means split before scheduling if possible). Order of work follows the dependencies and the early-risk choice, not the ID.

| ID | Title | Description | Priority | Size | Requirements | NFR / ADR | Depends on | Design needed | Sprint | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| US-1 | Merge the Immich export slice | Get PR #2 (`agent/immich-export`, roadmap Phase 1) reviewed and merged: scan, faces, score guard, crash-safe export, safe undo. | Must | M | FR-1, FR-7, FR-10, FR-11, FR-12, FR-29, FR-30 | NFR-3, NFR-4, ADR-4, ADR-6 | none | no (already built) | - | Done (PR #2 merged into main, e78faff) |
| US-2 | Record quality signals and metadata | `scan` records blur, brightness, overexposure, dimensions, camera, GPS and source (camera, screenshot, download), with a schema upgrade that keeps rows. | Must | M | FR-15, FR-16 | NFR-3, ADR-2 | US-1 | yes (new signals module, schema migration) | sprint-1 | Planned |
| US-3 | Group duplicate photos | Perceptual hash, duplicate groups, best-in-group pick, `duplicates` command. | Must | M | FR-14 | ADR-5 | US-2 | yes (new signals component) | - | Not started |
| US-4 | Local VLM client with cache | Ollama client on loopback only, structured JSON schema, resize, validation, cache by hash, `vlm` command for a list of photos. | Should | M | FR-4, FR-13, FR-18 | NFR-2, NFR-6, NFR-12, ADR-3 | US-1 | yes (new component and interface) | - | Not started |
| US-5 | Benchmark VLM models and contact sheet | Compare 32B and 7B on 20 photos for speed and agreement; HTML contact sheet of photos, signals and VLM output. | Should | M | FR-4, FR-18 | NFR-1, ADR-3 | US-2, US-3, US-4 | yes (new report output) | - | Not started |
| US-6 | Score photos with default rules and reasons | Hand-weighted score from available signals sets type, value (0.7 and 0.3 zones, Maybe when unsure) and a reason string; Immich export keeps working. | Must | L | FR-2, FR-3, FR-4, FR-5, FR-25 | BR-4, BR-6, ADR-5 | US-1, US-2, US-3 | yes (new scoring model and reasons) | - | Not started |
| US-7 | Preview sorted folders with a dry run | `apply` dry run for `Keep/Memories/People`, `Keep/Memories/Moments`, `Keep/Reference`, `Maybe`, `Toss` with counts; writes nothing. | Must | M | FR-6, FR-8, FR-9 | BR-3, ADR-4 | US-6 | yes (new routing plan) | - | Not started |
| US-8 | Apply sorted copies and undo | `apply --yes` copies into the Sorted folders with a manifest; `undo --last-run` generalised to every target; originals hash-checked. | Must | L | FR-6, FR-7, FR-9, FR-10, FR-11 | NFR-3, NFR-4, ADR-4 | US-1, US-7 | no (extends the Immich pattern inside routing) | - | Not started |
| US-9 | Run the VLM over the whole library | Resumable full pass with progress, stop and resume with no repeated calls, time estimate. | Should | M | FR-4, FR-18 | NFR-1, NFR-5, ADR-3 | US-5 | no (uses the US-4 client) | - | Not started |
| US-10 | Cluster photos into events | `event_id`, `event_size`, `in_trip_cluster` from time and GPS, `events` command. | Should | M | FR-17 | ADR-5 | US-2 | yes (new clustering component) | - | Not started |
| US-11 | Cluster faces | Store face embeddings and unnamed clusters, with people count and group size. | Should | M | FR-19 | NFR-8, ADR-6 | US-1 | yes (new data model for embeddings) | - | Not started |
| US-12 | Review app shell and People screen | FastAPI app on 127.0.0.1 with Origin check; name a face cluster once and tag `person:`, `rel:` and selfie. | Should | L | FR-20, FR-21 | NFR-11, ADR-1, ADR-6 | US-11 | yes (new web app and API) | - | Not started |
| US-13 | Use VLM and event signals in scoring | Extend default scoring with VLM type, ephemeral text, event and face-count inputs and matching reasons. | Should | M | FR-4, FR-17, FR-18, FR-19 | ADR-5 | US-6, US-9, US-10, US-11 | no (extends US-6 structure) | - | Not started |
| US-14 | Run report screen | Screen that shows the dry-run counts per folder and a confirm button. | Should | S | FR-8, FR-9 | NFR-11, BR-3 | US-7, US-12 | no (new screen in existing app) | - | Not started |
| US-15 | Calibrate screen and labels | Stratified sample of about 100 photos, keys K, M, T, Z, labels stored by file hash and kept across re-scans. | Should | L | FR-22, FR-23 | NFR-10, ADR-2, ADR-5 | US-6, US-12 | yes (new labels data model) | - | Not started |
| US-16 | Train the taste model | Train on labels, hold out about 20, report agreement, fall back to hand weights below the minimum, show the model's reason. | Should | M | FR-24, FR-25 | BR-6, ADR-5 | US-15 | yes (new model component) | - | Not started |
| US-17 | Review grid for Maybe and Toss | Grid with reasons, multi-select, move to Keep or Toss, recorded in the manifest and undoable. | Should | M | FR-26 | NFR-10, ADR-4 | US-8, US-12 | no (new screen using manifest API) | - | Not started |
| US-18 | Toss quarantine with 30-day expiry | Toss copies are held 30 days; trash only after the owner confirms; nothing removed otherwise. | Should | M | FR-27 | BR-2, ADR-4 | US-8, US-17 | yes (new expiry and confirm flow) | - | Not started |
| US-19 | Learn from corrections | Corrections in the Review grid become labels and the model retrains. | Should | M | FR-28 | ADR-5 | US-16, US-17 | no (links existing parts) | - | Not started |
| US-20 | Ask only about uncertain photos | Calibrate screen ranks photos by uncertainty and asks about the least sure first. | Could | S | FR-35 | ADR-5 | US-16, US-19 | no | - | Not started |
| US-21 | Browse the library | Library view by type, tag, event or year. | Could | M | FR-31 | ADR-1 | US-12, US-10 | no (new screen in existing app) | - | Not started |
| US-22 | Search by description | Search box over VLM descriptions. | Could | S | FR-32 | ADR-2, ADR-3 | US-9, US-21 | no | - | Not started |
| US-23 | Watch mode for new photos | New photos are analysed and scored; routing still needs confirmation. | Could | M | FR-33 | BR-3, ADR-4 | US-8, US-13 | yes (new background process) | - | Not started |
| US-24 | Report on success targets | `report` command computes Toss memories, Maybe share and held-out agreement on the real library. | Should | M | FR-34 | NFR-7, ADR-5 | US-16, US-17 | no (read-only queries) | - | Not started |
| US-25 | Keep private data out of git | Test or check that nothing under `data/` or `output/` is tracked and that fixtures are generated. Enabler. | Should | S | none (enabler for BR-8) | NFR-8, BR-8 | US-1 | no | sprint-1 | Planned |

Suggested order: US-1, then US-4 (VLM client, needs only US-1), US-2, US-3, US-5 (benchmark, needs US-2, US-3 and US-4, so the early-risk check comes as soon as its inputs exist), then US-6, US-7, US-8 (MVP complete), then US-9 to US-14, US-15 to US-19, US-20 to US-25.

## Requirements coverage

| Requirement | Priority | Stories | Note |
|---|---|---|---|
| FR-1 | Must | US-1 | Scan exists in the unmerged PR #2 |
| FR-2 | Must | US-6 | |
| FR-3 | Must | US-6 | |
| FR-4 | Must | US-4, US-5, US-6, US-9, US-13 | Default type from signals in US-6; VLM type later |
| FR-5 | Must | US-6 | |
| FR-6 | Must | US-7, US-8 | |
| FR-7 | Must | US-1, US-8 | |
| FR-8 | Must | US-7, US-14 | |
| FR-9 | Must | US-7, US-8, US-14 | |
| FR-10 | Must | US-1, US-8 | |
| FR-11 | Must | US-1, US-8 | |
| FR-12 | Must | US-1 | |
| FR-13 | Must | US-4 | Also constrains every story (NFR-2) |
| FR-14 | Should | US-3 | |
| FR-15 | Should | US-2 | |
| FR-16 | Should | US-2 | |
| FR-17 | Should | US-10, US-13 | |
| FR-18 | Should | US-4, US-5, US-9, US-13 | |
| FR-19 | Should | US-11, US-13 | |
| FR-20 | Should | US-12 | |
| FR-21 | Should | US-12 | |
| FR-22 | Should | US-15 | |
| FR-23 | Should | US-15 | |
| FR-24 | Should | US-16 | |
| FR-25 | Should | US-6, US-16 | |
| FR-26 | Should | US-17 | |
| FR-27 | Should | US-18 | |
| FR-28 | Should | US-19 | |
| FR-29 | Should | US-1 | |
| FR-30 | Should | US-1 | |
| FR-31 | Could | US-21 | |
| FR-32 | Could | US-22 | |
| FR-33 | Could | US-23 | |
| FR-34 | Should | US-24 | |
| FR-35 | Could | US-20 | |
| NFR-1 | applies | US-5, US-9 | Benchmark and full pass timing |
| NFR-2 | applies | US-4 | Cited as acceptance criterion in every story that touches the network |
| NFR-3 | applies | US-1, US-2, US-8 | |
| NFR-4 | applies | US-1, US-8 | |
| NFR-5 | applies | US-9 | |
| NFR-6 | applies | US-4 | |
| NFR-7 | applies | US-24 | |
| NFR-8 | applies | US-11, US-25 | |
| NFR-9 | applies | all stories | Each story is one PR and leaves `main` green |
| NFR-10 | applies | US-15, US-17 | Proposed target, unconfirmed |
| NFR-11 | applies | US-12, US-14 | |
| NFR-12 | applies | US-4 | |
| BR-9 | n/a | not covered | Process rule for the analyst, no code. |

No Must requirement is uncovered. Gaps: none for FR or NFR. Not covered by any story: BR-9 (reason above), the optional purge command for face embeddings and VLM descriptions (architecture feedback, no requirement yet), and the Immich privacy manual check (owner's task, inside US-1 as "Manual (user)").

## Assumptions
- The architecture was still draft and the ADRs proposed when this backlog was written. They are now approved and accepted.
- MVP is "sort-and-undo with default scoring" (owner's answer). It has no VLM, faces or UI. Default scoring in US-6 therefore uses only signals from US-2 and US-3 (quality, metadata, duplicates) and the existing placeholder face flag.
- Slicing follows the 17 phases of `docs/specs/roadmap.md`. Phases 11 and 14 were split into US-7, US-8 and US-14 so that the CLI path is separate from the screen. Phase 17 was split into US-21, US-22, US-23 and US-24.
- Roadmap Phase 1 is US-1. PR #2 has since been merged. US-1 is a review-and-merge story with no new code. Its remaining work was the merge, now done, and the manual 50-photo Immich check.
- Priorities for Should and Could come from the requirements file, which the owner has not yet confirmed (requirements A1).
- Architect's assumed answers are used and kept as Could or Should: watch mode analyses and scores but does not route without confirmation (US-23); Toss photos stay in quarantine forever if removal is never confirmed (US-18); no purge command story exists yet.
- US-4 and US-5 are Should but scheduled early because the owner chose VLM speed as the first risk.
- US-25 is a technical enabler. It cites NFR-8 and BR-8.
- Sizes are rough. L stories (US-6, US-8, US-12, US-15) may be split when scheduled.
- The photo folder path is still unknown and is needed from US-2 onwards for manual checks.

## Risks
- The 32B model may not meet NFR-1 (12 hours). US-5 settles it; if it fails, US-9 and US-13 change.
- US-6 is L and carries the first scoring design. A wrong design here affects US-13 and US-16.
- The architecture is a draft, so ADR changes could invalidate "design needed" flags and dependencies.
- US-1 depends on the user's merge decision and a manual Immich check that has not been run.
- Labels (US-15) need the owner to label about 100 photos by hand; the 80% target (NFR-7) cannot be checked until then.
- Phases using InsightFace (US-11) carry an unchecked model licence question.

## Open questions
1. Are the Should and Could priorities right (requirements A1)? Should the Immich export be Must?
2. Are NFR-1 (12 hours) and NFR-10 (200 ms, 2 s) confirmed? (architecture, proposed)
3. Should a story be added for a purge command for face embeddings and VLM descriptions? No requirement covers it yet.
4. Watch mode (FR-33): analyse only, or also route? Backlog assumes analyse only.
5. Toss quarantine (FR-27): what if removal is never confirmed? Backlog assumes files stay.
6. Does the Immich folder duplicate or replace `Keep/Memories/People`? This affects US-7 and US-8 scope.
7. Is the photo folder path available, and are there subfolders to skip?
8. Is the InsightFace model licence acceptable (affects US-11)?

## Change log
- 2026-11-15: Sprint 1 planned: US-2 and US-25. US-1 marked Done after PR #2 merged (e78faff). US-25 was chosen as the "design no" story at the owner's request because no Must story with design no could start; it is a Should enabler.
- 2026-11-13: First draft. 25 stories created from the approved requirements, the draft architecture (draft at the time), the roadmap and the owner's answers (MVP, slicing, early risk, Immich as US-1, architect gaps as assumptions).
