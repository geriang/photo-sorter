# ADR-2: One SQLite file for all state

Status: accepted

## Context
The tool stores per-photo signals, VLM results (cached by file hash), face data, labels, tags, manifests and run history for about 4,000 photos. Labels and VLM results are expensive to recreate (the owner's time, hours of model time) and must survive re-scans. Everything is git-ignored and private.

## Options considered
1. **A single SQLite file in `data/db/`, kept indefinitely, with versioned schema migrations.**
   - Pros: already used; transactional (needed for crash-safe manifests); no server; easy to back up by copying one file.
   - Cons: one writer at a time (fine for one user); needs a migration discipline.
2. **SQLite plus JSON files for the VLM cache.**
   - Pros: cache is easy to inspect.
   - Cons: two stores that can drift apart; no transaction across them.
3. **A server database such as PostgreSQL.**
   - Pros: concurrency.
   - Cons: needless operation burden for one user and 4,000 rows.

## Decision
Option 1. Keys for results are the photo's sha256 so that results follow the file content, not its path. Schema changes go through migrations that keep existing rows. Thumbnails stay as files in `data/thumbnails/`, referenced from the database. SQLite runs in WAL mode with foreign keys on.

## Consequences
- Re-scans must upsert, never replace rows (FR-12).
- Labels and VLM output are kept indefinitely. A purge command for descriptions can be added later; it is not required now.
- The owner should back up `data/db/` before large runs (a risk, see architecture.md).

## Related
FR-10, FR-12, FR-22, FR-24, FR-28; NFR-3, NFR-5, NFR-8.
