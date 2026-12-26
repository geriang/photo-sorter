# US-2: Record quality signals and metadata

## Status
Status: approved

## Story
As the library owner, I want `scan` to record how sharp, bright and well exposed each photo is and where it came from, so that later scoring can tell blurry, accidental or screenshot photos from good ones.

## Requirements
- FR-15 (technical quality: blur, brightness, overexposure)
- FR-16 (date, location, camera, source: camera, screenshot or download)
- NFR-3 (originals unchanged; files only opened for reading)
- NFR-9 (`main` stays green)
- ADR-2 (one SQLite file, migrations keep existing rows, results keyed by sha256)

## Acceptance criteria
- **AC-1** (FR-15) Given a generated sharp image and a blurred copy of it, when `scan` runs on a folder with both, then the blur value stored for the sharp image is higher than for the blurred copy. Verify with a pytest test.
- **AC-2** (FR-15) Given a generated dark image, a mid-tone image and a mostly white image, when `scan` runs, then the stored brightness is lowest for the dark one and highest for the white one, and the overexposure value is highest for the white one. Verify with a pytest test.
- **AC-3** (FR-16) Given generated images with known width and height, when `scan` runs, then the stored dimensions equal the real ones, for JPEG, PNG and HEIC. Verify with a pytest test.
- **AC-4** (FR-16) Given a generated JPEG with EXIF camera model, GPS position and front or rear camera set, when `scan` runs, then those values are stored. Given an image with none of them, then the fields are empty (NULL) and `scan` does not fail. Verify with pytest tests.
- **AC-5** (FR-16) Given files named like a screenshot (for example `Screenshot 2026-01-01 at 10.00.00.png`), a camera name (for example `IMG_0001.JPG` with a camera model in EXIF) and an unrecognised name with no camera EXIF, when `scan` runs, then `source` is `screenshot`, `camera` and `download` respectively. Verify with a table-driven pytest test. The exact filename patterns are for the design to define.
- **AC-6** (ADR-2, FR-12) Given a database created by the previous schema that already holds rows with `has_people`, `group_size`, `type`, `value`, `score` and `reason` set, when the new code opens it and `scan` runs again, then no row is lost, those six columns are unchanged, and the new columns are filled for the photos found. Verify with a pytest test that builds the old-schema database by hand.
- **AC-7** (ADR-2) Given a database already at the new schema, when it is opened again, then the upgrade does nothing and raises no error (it can be run twice). Verify with a pytest test.
- **AC-8** (NFR-3) Given a source folder, when `scan` runs, then the sha256 of every file in the folder is the same before and after. Verify with a pytest test using the existing originals-unchanged pattern.
- **AC-9** (NFR-9) Given the change is complete, when the full test suite runs, then 0 tests fail, and no test from before the story has been deleted or skipped. Verify with `PYTHONPATH=src python3 -m pytest -q`.
- **AC-10** (FR-15, FR-16) Given about 30 real photos on the Mac, when the owner runs `scan` and inspects the stored values for a few of them, then blur, brightness, camera and source look right. **Manual (user).**

## Out of scope
- Using the new signals in scoring (US-6).
- Perceptual hash and duplicate groups (US-3).
- Event clustering and the `in_trip_cluster` signal (US-10).
- Any VLM call, face work or UI.
- Choosing blur or brightness thresholds for Keep, Maybe or Toss.

## Dependencies
- US-1 (merged: PR #2 is on `main` as `e78faff`).
- OpenCV is a new dependency named in the plan and roadmap Phase 2; pin its version.

## Design needed
Yes. It adds a new signals component and a schema migration, which is a new pattern for this code base.

## Branch name
`agent/us-2-quality-signals-metadata`

## Notes
- Roadmap Phase 2. The schema upgrade must keep existing rows. `scan` currently uses an upsert (`ON CONFLICT(sha256) DO UPDATE`) and must keep doing so.
- All test images are generated in `tmp_path`. No real photos in the repo.
- Missing or unreadable metadata is stored as empty and must not stop a scan.
- The photo folder path is still unknown (backlog open question 7). It is needed only for AC-10.
