# ADR-1: Python local package with a CLI and a localhost web UI

Status: accepted

## Context
A single owner runs the tool on a single workstation. The tool needs image libraries (HEIC, EXIF, OpenCV), face detection and a local model client. The code already exists as a Python 3.11 package with a `photosorter` CLI (`pyproject.toml`). The plan calls for a simple visual review UI on localhost.

## Options considered
1. **Python package, CLI plus FastAPI and plain HTML/JS UI, installed in a venv.**
   - Pros: matches the existing code; best ecosystem for imaging and ML; no packaging effort; single-key labelling is easy in plain JS.
   - Cons: the owner manages a venv and pinned dependencies; no double-click app.
2. **Docker container for the app.**
   - Pros: reproducible environment.
   - Cons: photo mounts add complexity; Ollama still runs on the host; little benefit for one user.
3. **Packaged macOS app (for example Swift or Electron).**
   - Pros: friendlier to run.
   - Cons: large extra effort; the imaging and ML stack would have to be rewritten or bundled; the owner is technical.
4. **Streamlit or Gradio for the UI.**
   - Pros: fast to build.
   - Cons: single-key labelling is awkward (the plan rejects them).

## Decision
Option 1. One Python package (`src/photosorter/`) with a `photosorter` CLI and a FastAPI app serving plain HTML/JS (or htmx). Dependencies are pinned in `pyproject.toml`. Heavy optional parts (InsightFace) are optional extras. Docker is used only for Immich.

## Consequences
- Both CLI and UI call the same core modules, so behaviour (dry-run, undo) is identical.
- The owner must install Python 3.11+ and keep pins current.
- No hosted or multi-user deployment is supported. That is out of scope.

## Related
FR-1 to FR-35 (all), FR-26, FR-22; NFR-9, NFR-10.
