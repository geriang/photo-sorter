# Architecture: Photo Sorter

## Status
Status: approved

Based on `docs/requirements/requirements.md` (Status: approved). Decisions are in `docs/architecture/adr/` (all accepted).

## Context and constraints
- One owner, about 4,000 personal still photos (JPEG, PNG, HEIC) in ordinary folders on a single workstation.
- Everything runs locally. The only network call allowed is to the local Ollama endpoint. [BR-5, FR-13]
- Originals are never modified. Output is copies only, with preview, confirm and undo. [BR-1 to BR-3]
- Existing code: Python 3.11 package `photosorter` (CLI, SQLite, scan, faces, scoring placeholder, Immich export). Roadmap of 17 phases in `docs/specs/roadmap.md`. The Immich export must keep working in every phase.
- Ollama is the model runtime. `qwen2.5vl:32b` is pulled; `qwen2.5vl:7b` is not.
- No private data in the repository. Tests use generated images only.

## Non-functional requirements
Each target below is measurable. Targets marked (proposed) were set by the architect and need the owner's confirmation.

| ID | Quality | Target | Related requirements | Verification |
|---|---|---|---|---|
| NFR-1 | Throughput | The full VLM pass over about 4,000 photos finishes in at most 12 hours (average at most 10.8 s per photo) on the owner's workstation, using the chosen model. | FR-4, FR-18 | Phase 5 benchmark on 20 photos gives s/photo; Phase 6 overnight run timing. |
| NFR-2 | Local-only | 0 connections from the app to any non-loopback address at run time. A non-loopback model endpoint is refused. | FR-13, BR-5 | Unit test with a fake server and a non-local endpoint; a test that patches sockets and fails on external hosts; manual check with a network monitor. |
| NFR-3 | Originals integrity | After apply and undo, 100% of original files have the same sha256 as before. Source folders are only opened for reading. | FR-7, BR-1 | Automated hash comparison test (exists); re-run on the real library by the owner. |
| NFR-4 | Crash-safe writes and undo | After a failure at any point in a run, `undo --last-run` removes 100% of files the run wrote. 0 files overwritten. 0 deletions outside the output folder. | FR-10, FR-11, BR-3 | Regression tests with injected failures on the first and last item; unsafe-row tests. |
| NFR-5 | Resumability | After an interrupted VLM or scoring run, a resume makes 0 repeated model calls for photos already cached, and at most 1 photo of work is lost. | FR-12 | Test that interrupts a run and counts fake-server calls. |
| NFR-6 | Model output validity | 100% of stored VLM results pass the JSON schema. A failed or invalid result is stored as failed and the photo is routed to Maybe, never Toss. | FR-3, FR-5, FR-18 | Schema tests with malformed fake responses. |
| NFR-7 | Decision quality | On the owner's labelled set: fewer than 1 in 100 Keep-labelled photos routed to Toss; Maybe under 20% of the library; at least 80% agreement on about 20 held-out labels. | FR-2, FR-24, FR-34 | `report` command in roadmap Phase 17, run by the owner on the real library. |
| NFR-8 | Data privacy | 0 files under `data/` or `output/` are tracked by git. Face embeddings, descriptions and labels exist only in the local database and data folders. | BR-5, BR-8, FR-19 | A test or CI check that `git ls-files` shows none of these paths; review of `.gitignore`. |
| NFR-9 | Maintainability | `main` has 0 failing tests. Each roadmap phase is one PR. Core modules (ingest, signals, vlm, faces, scoring, labeling, routing, db, review) have no imports from the review UI. | All | `pytest` run; code review against the layering rule in this document. |
| NFR-10 | Usability of review | In the review UI on the Mac: a key press labels a photo and shows the next one within 200 ms (excluding image load); a grid page of 200 thumbnails is visible within 2 s. (proposed) | FR-22, FR-26 | Manual timing with the browser developer tools on the real library. |
| NFR-11 | UI exposure | The web server listens on 127.0.0.1 only. Requests that change data are rejected if the Origin header is not the local server. | FR-13, BR-5 | API tests using a test client; a check of the bound address. |
| NFR-12 | Portability and change | Changing the model or runtime needs only a config change (0 code changes). Supported platform: macOS on Apple silicon, Python 3.11 or later. | FR-4 | A test that loads a different model name from config; documented install steps. |

## Technology stack
| Area | Choice | Why |
|---|---|---|
| Language | Python 3.11 or later | Existing code; imaging and ML libraries (ADR-1) |
| Packaging | pip install into a venv, versions pinned | Simple for one technical owner (ADR-1) |
| Storage | SQLite single file, migrations | Transactions for undo, no server (ADR-2) |
| Image handling | Pillow, pillow-heif, piexif | Already in use; HEIC and EXIF |
| Quality and duplicates | OpenCV (blur), imagehash (perceptual hash) | Fast classical signals |
| Vision model | Qwen2.5-VL through Ollama, 32B default, 7B candidate | Owner's choice (ADR-3) |
| Faces | InsightFace behind an interface | Consistent named people (ADR-6) |
| Scoring and learning | Hand weights, then scikit-learn logistic regression or small tree | Explainable (ADR-5) |
| Review UI | FastAPI, plain HTML and JS (or htmx) | Single-key labelling (ADR-1) |
| Gallery | Immich in Docker, pinned v3.3.6 or later, read-only mount | Existing slice (ADR-6) |
| Tests | pytest with generated images and stub detectors | Existing |

## Architecture overview
One Python package with a layered design. A CLI and the local web UI are thin front ends over the same core services.

```mermaid
flowchart LR
  CLI[CLI] --> SVC[Services: scan, analyse, score, apply, undo, report]
  UI[Review UI on 127.0.0.1] --> SVC
  SVC --> ING[ingest: scan, hash, EXIF]
  SVC --> SIG[signals: blur, brightness, phash, duplicates, events]
  SVC --> VLM[vlm: Ollama client and cache]
  SVC --> FAC[faces: detector, clusters, names]
  SVC --> SCO[scoring: default weights, taste model, reasons]
  SVC --> LAB[labeling: sample, labels]
  SVC --> RTE[routing: plan, copy, manifest, undo, quarantine, Immich target]
  ING --> DB[(SQLite)]
  SIG --> DB
  VLM --> DB
  FAC --> DB
  SCO --> DB
  LAB --> DB
  RTE --> DB
  VLM -->|HTTP localhost:11434| OLL[Ollama]
  ING -->|read only| SRC[(Original photos)]
  RTE -->|copies only| OUT[(output/Sorted)]
  OUT -->|read-only mount| IMM[Immich in Docker]
```

### Components and responsibilities
| Component | Responsibility |
|---|---|
| `ingest` | Walk the source folder, skip configured folders, hash files, read EXIF, detect source type. Upsert rows, never replace them. |
| `signals` | Blur, brightness, overexposure, perceptual hash, duplicate groups, best-in-group, event clustering. |
| `vlm` | Local Ollama client: loopback check, resize, schema validation, cache by sha256 and model, resumable batch. |
| `faces` | Detector interface, embeddings, clustering, names and tags. |
| `scoring` | Hand weights, taste model, value zones, reason strings. Deterministic training. |
| `labeling` | Stratified sample, label storage by file hash, undo of last label, uncertainty ranking. |
| `routing` | Build a plan from the database, dry run, copy with manifest, two-phase undo, Toss quarantine, Immich target. The only code allowed to write output files. |
| `db` | Schema, migrations, queries. |
| `review` | FastAPI screens: Calibrate, Review grid, People, Library, Run report. Contains no business logic. |
| `report` | Computes the three success measures. |

Layering rules: `review` and the CLI depend on services; services depend on domain modules; domain modules do not depend on `review`. Only `routing` writes outside `data/`. Detailed class design is left to the story designs.

### Data flow
1. `scan` finds photos and writes file rows keyed by sha256.
2. Analysis steps (signals, faces, VLM) add columns or rows per photo. Each step is re-runnable and skips finished work.
3. `score` reads all signals and labels, and writes type, value, score and reason.
4. `apply` builds a plan from the database. Dry run prints counts per folder. With confirmation it copies files and records a manifest.
5. The owner reviews Maybe and Toss in the UI. Corrections become labels, and the model retrains. Moves are manifest entries.
6. `undo --last-run` reverses the last run using the manifest.

## Deployment and environment
- Runs on the owner's workstation. App in a Python venv. Ollama runs on the host as a separate process.
- Config in `config/config.toml` (git-ignored): source path, output path, skip folders, model, scoring thresholds, safety, Immich.
- State in `data/` (database, thumbnails). Output in `output/` (reports, manifests, `Sorted/`). Both are git-ignored.
- Immich runs in Docker using `scripts/immich/` files, with the export folder mounted read-only.
- Disk: copies roughly double the library size. The owner reports plenty of free space.
- Backup: the owner copies `data/db/` before large runs. The app does not back up by itself.
- Operations: long runs are started from the CLI and can be stopped and resumed.

## Security and privacy
- Local-only: the Ollama client accepts only loopback endpoints (NFR-2). Models are pulled by the owner, never by the app.
- The review server binds to 127.0.0.1, has no login, and checks Origin on write requests (NFR-11). Any local process of the same user can still reach it. This is accepted for a single-user machine.
- Path safety: every write and every undo deletion is checked to be inside the output folder, not a symlink out, and not an original (ADR-4).
- Sensitive data: face embeddings, VLM descriptions, labels and thumbnails are personal data. They stay in `data/` and are git-ignored (NFR-8). Logs must not contain file names beyond what the owner needs, and must never contain tokens.
- Dependencies are pinned and few. InsightFace needs a one-off model download that the owner does by hand.
- Immich: pinned version, read-only mount, ML container off or on an internal network. The server can still reach the internet unless the owner turns off its outbound features. Claims are unverified until the owner's manual check.
- Retention: all data kept until the owner deletes it. A purge command for VLM descriptions is optional and not yet required.

## Requirements coverage
| Requirement | Addressed by |
|---|---|
| FR-1 | `ingest` component; ADR-1, ADR-2 |
| FR-2, FR-3 | ADR-5; NFR-6, NFR-7 |
| FR-4 | ADR-3, ADR-5; NFR-1, NFR-12 |
| FR-5 | ADR-5; NFR-6 |
| FR-6 | ADR-4 (`routing`) |
| FR-7 | ADR-4; NFR-3 |
| FR-8, FR-9 | ADR-4 (dry run default, explicit confirm) |
| FR-10, FR-11 | ADR-4; NFR-4 |
| FR-12 | ADR-2 (upsert by sha256); NFR-5 |
| FR-13 | ADR-3; NFR-2, NFR-11 |
| FR-14 | `signals` component (perceptual hash, duplicate groups); ADR-5 for use in score |
| FR-15, FR-16 | `signals` and `ingest` components; ADR-5 |
| FR-17 | `signals` component (event clustering) |
| FR-18 | ADR-3 (VLM fields), ADR-5; NFR-6 |
| FR-19, FR-20, FR-21 | ADR-6 (`faces`), `review` People screen; NFR-8 |
| FR-22, FR-23 | `labeling` and `review` Calibrate screen; ADR-5; NFR-10 |
| FR-24, FR-25 | ADR-5; NFR-7 |
| FR-26 | `review` Review grid, ADR-4 (moves in manifest); NFR-10 |
| FR-27 | ADR-4 (quarantine, confirmation) |
| FR-28 | ADR-5; `labeling` |
| FR-29, FR-30 | ADR-6 (Immich target), ADR-4 |
| FR-31, FR-32 | `review` Library screen; VLM descriptions stored per ADR-2, ADR-3 |
| FR-33 | Watch mode as a service over `ingest` and the analysis steps; no new ADR, design left to the story design |
| FR-34 | `report` component; NFR-7 |
| FR-35 | `labeling` uncertainty ranking; ADR-5 |
| BR-1, BR-2, BR-3 | ADR-4; NFR-3, NFR-4 |
| BR-4, BR-6 | ADR-5 |
| BR-5 | ADR-3, ADR-6; NFR-2, NFR-8, NFR-11 |
| BR-7 | ADR-6 (tags, single People category) |
| BR-8 | NFR-8 |
| BR-9 | no architectural impact (process rule for the analyst) |

## Requirement feedback
No requirement was changed. Gaps found:
- Requirements "Quality expectations" gave no numbers. NFR-1, NFR-10 and the thresholds in NFR-5 are the architect's proposals and need the owner's confirmation.
- FR-8 and FR-9 do not say whether dry run is also the default for the UI. Assumed yes (ADR-4).
- FR-27 and open question 5: what happens if the owner never confirms removal. Assumed nothing is removed and files stay in quarantine.
- FR-29 and open question 3: the relationship between the Immich folder and `Keep/Memories/People` is undecided. This may mean storing two copies of the same photo. It has no architectural effect until decided, but affects disk use and undo scope.
- FR-33 (watch mode) does not say whether new photos are routed automatically or only analysed. Assumed analysed and scored only; routing still needs confirmation (BR-3).
- Requirements do not state a limit on the number of photos. 4,000 is an assumption in A4. Behaviour above about 20,000 photos is not designed for.
- Face embeddings are biometric data and no requirement covers deleting them. Consider a requirement for a purge command.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| The 32B model is too slow for NFR-1 | Overnight run takes over 12 hours | Phase 5 benchmark; fall back to 7B or run the VLM only on undecided photos (ADR-3) |
| The VLM returns invalid JSON or wrong judgements | Wrong routing | Schema check, failed results go to Maybe, owner labels (NFR-6, ADR-5) |
| Hard kill during a copy leaves a truncated file | Bad copy in output | Manifest row covers it; undo removes it (ADR-4) |
| Schema migration damages the database | Lost labels and cache | Owner backs up `data/db/`; migrations tested on a populated database |
| Fewer than the needed labels | Targets in NFR-7 not met | Hand weights until enough labels; report the gap |
| Immich privacy claims untested | Photo metadata may leave the machine | Owner's manual check; ML off by default; turn off outbound server features |
| Local process reaches the review UI | Other local software could change labels or trigger runs | 127.0.0.1 binding and Origin check; accepted for single-user machine |
| InsightFace model download and licence | Setup friction; licence terms for models may restrict use | Check the model licence before use (not checked here); the detector is behind an interface so it can be replaced |
| Python or library versions drift | Broken installs | Pinned versions; `main` must be green |

## Open questions
1. Do you confirm the proposed targets: NFR-1 (12 hours), NFR-10 (200 ms key response, 2 s grid)?
2. Should a purge command for face embeddings and VLM descriptions be required?
3. Should watch mode only analyse new photos, or also route them (with confirmation)?
4. Does the Immich folder duplicate `Keep/Memories/People` or replace it?
5. What happens to Toss photos if removal is never confirmed?
6. Is InsightFace's model licence acceptable for your use? (Not checked.)

## Change log
- 2026-11-13: First draft from `docs/requirements/requirements.md`, the existing code and plan, and the owner's answers on priorities (safety and privacy first), a 12-hour run target, a localhost-only UI, one SQLite file and a local Python package. ADR-1 to ADR-6 written as proposed.
