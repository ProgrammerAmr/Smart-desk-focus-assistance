# CLAUDE.md

## Project
Smart Desk Focus Assistant is a local web app for a university student who studies PDFs on a laptop. It watches the webcam, notices signs of distraction (eyes closed, head turned away, phone in view, nobody at the desk), alerts the student, and shows a session report. It is a portfolio and learning project. The owner must be able to explain every line that gets merged.

## Current milestone
See `docs/progress.md` for the current milestone and `docs/roadmap.md` for its details. Work on that milestone only.

## Source of truth
1. `docs/product-contract.md`: behaviour, thresholds, acceptance criteria (AC-n)
2. `docs/ai-design.md`: models, signals, evaluation
3. `docs/architecture.md`: modules, data model, API
4. `docs/adr/`: why each decision was made

When code and docs disagree, or two docs disagree, stop and ask.

## Stack
Python 3.11+, OpenCV, MediaPipe Face Landmarker, Ultralytics YOLO26n, FastAPI, pyttsx3. React + Vite in JavaScript. pytest. Runs on Ubuntu, CPU only.

## Commands
Each command works from the milestone in brackets. Update this list when one changes.
- Install backend [M1]: `python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt`
- Preview window [M1]: `python -m backend.preview` (add `--source path/to/clip.mp4` for a file)
- Tests [M1]: `pytest`
- Server [M12]: `python -m backend`
- Frontend [M13]: `cd frontend && npm install && npm run dev`
- Evaluation [M16]: `python -m evaluation.run`

## Repo map
- `backend/signals.py` the `Signals` data passed from perception to focus
- `backend/pipeline.py` connects the modules, with no rules of its own
- `backend/settings.py` every threshold in the contract
- `backend/source/` camera or video file, gives timestamped frames
- `backend/perception/` the only place that uses MediaPipe or YOLO, turns a frame into `Signals`
- `backend/focus/` calibration and rules, turns `Signals` into states and events
- `backend/pomodoro/` study and break timer
- `backend/alerts/` voice and desktop notifications
- `backend/sessions/` JSON log and report numbers
- `backend/api/` FastAPI, passes data and decides nothing
- `frontend/` three React screens
- `evaluation/`, `tests/`, `docs/`

## Module rules (checkable)
- `focus/` and `pomodoro/` never import OpenCV, MediaPipe, Ultralytics, FastAPI or another `backend` module. The one exception is `backend/signals.py`.
- Only `perception/` imports MediaPipe or Ultralytics.
- `api/` contains no thresholds and no focus rules.
- Durations come from frame timestamps, never from counting frames.
- No image or video is ever written to disk by the app.
- The server listens on `127.0.0.1` only.

## Working rules
- Propose a plan first. Write code only after the owner approves it.
- One task at a time. Do not touch files outside the task.
- Do not add a dependency without asking and saying why it is needed.
- Do not delete or weaken a test to make it pass.
- Do not commit, push or merge without explicit permission.
- Never commit test clips, session logs, model files or `CLAUDE.local.md`.
- If a change contradicts an ADR, say so and propose a new ADR.
- Prefer plain, readable code. The owner is learning, so name things clearly and avoid clever shortcuts.
- After each change, say in plain language: what changed, why, how to check it, and any risk. Report real test output.
- Do not write in `docs/learning-log.md`. The owner writes it.

## Definition of done
The milestone's acceptance criteria pass, tests pass, docs are updated, and the owner has explained the code in their own words.
