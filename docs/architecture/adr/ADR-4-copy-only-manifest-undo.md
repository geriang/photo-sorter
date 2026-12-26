# ADR-4: Copy-only routing with a manifest and two-phase undo

Status: accepted

## Context
The top concern is trust: originals must stay intact, nothing is deleted automatically, every write is previewed and undoable (BR-1 to BR-3). A crash in the middle of a run must not leave files that undo cannot find. The Immich slice already implements this pattern and its regression tests encode it.

## Options considered
1. **Copy into a separate `Sorted/` folder, record every copy in a manifest row committed before or with the copy, validate all rows before undo deletes anything.**
   - Pros: originals are never opened for writing; undo is exact; works after a crash.
   - Cons: roughly doubles disk use; per-item commits slow large runs a little.
2. **Hard links or symlinks.**
   - Pros: no extra disk.
   - Cons: a change through a link could change the original; undo and Immich behave differently; the owner has plenty of disk.
3. **Move files and keep an undo log.**
   - Pros: no extra disk.
   - Cons: violates BR-1.

## Decision
Option 1, generalised from the Immich code to all targets:
- Dry run is the default. Writing needs an explicit confirmation (`--yes` or the UI confirm).
- The `runs` row is committed first. Each copy gets a manifest row that is committed so that any file on disk is covered.
- Files are created exclusively (no overwrite). Name collisions are resolved case-insensitively with a hash suffix.
- Undo is two-phase: first validate every manifest row (inside the output folder, not a symlink out, not an original), then delete and prune empty folders. A run is marked undone only after phase two succeeds.
- Source folders are opened read-only by the code. A test compares sha256 of all originals before and after apply and undo.
- Toss photos go to a quarantine folder. After 30 days they may go to the OS trash only after the owner confirms. Moves between folders are manifest entries and are undoable.

## Consequences
- Disk use is about twice the library size.
- A hard kill during a copy can leave a truncated file with a committed row. Undo still removes it.
- Any new writer (review grid moves, quarantine) must use the same manifest API. No direct file writes elsewhere.

## Related
FR-6 to FR-11, FR-27, FR-29, FR-30; BR-1 to BR-3; NFR-3, NFR-4.
