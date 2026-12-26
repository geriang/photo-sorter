# ADR-6: Separate face library and a filtered folder for Immich

Status: accepted

## Context
Named people must be consistent across photos (FR-19 to FR-21), and the VLM must not identify people. Immich detects faces only after import, so it cannot choose what to import. The export (FR-29, FR-30) must show only photos with people that are worth keeping, and must not let Immich change files.

## Options considered
1. **InsightFace for detection, embeddings and clustering inside Photo Sorter. Export a filtered copy folder (`Sorted/Immich/YYYY/MM/`) that Immich reads as a read-only external library.**
   - Pros: Photo Sorter decides the set; consistent names across photos; Immich never touches originals or the sorter's data; works with Immich's machine learning off.
   - Cons: InsightFace needs a one-off model download; two face systems if Immich ML is on; Immich cannot write metadata back (read-only mount).
2. **Let the VLM identify people.**
   - Pros: one model.
   - Cons: unreliable, not consistent, and the plan forbids it.
3. **Import everything into Immich and filter there.**
   - Pros: no export step.
   - Cons: Immich would see all photos; it cannot filter by the sorter's decisions.

## Decision
Option 1. The face detector sits behind a small interface so tests can use a stub. Faces are stored with embeddings in SQLite and clustered; the owner names a cluster once (UI), which writes `person:<name>`, `rel:*` and `selfie` tags. The Immich export is one routing target that uses the manifest and undo of ADR-4. Immich runs in Docker with the pinned version, the export folder mounted read-only, and the machine learning container off by default or on an internal network without internet.

## Consequences
- The embedding data is sensitive biometric data. It stays in the local database only (see Security and privacy).
- The first manual check of the Immich lockdown is still the owner's task.
- How the Immich folder relates to `Keep/Memories/People` is undecided (open question).

## Related
FR-19 to FR-21, FR-29, FR-30; BR-5, BR-7; NFR-2, NFR-4, NFR-8.
