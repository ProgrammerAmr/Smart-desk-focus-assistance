# Architecture

One program (a modular monolith), divided into modules that each do one job.

```mermaid
flowchart TD
  SRC[source<br/>camera or clip] -->|timestamped frames| PER[perception<br/>MediaPipe + YOLO26n]
  PER -->|Signals| FOC[focus<br/>calibration + state machine]
  POM[pomodoro] -->|study or break| FOC
  FOC -->|alert| ALE[alerts<br/>voice + notification]
  FOC -->|observations and states| SES[sessions<br/>JSON + report numbers]
  FOC -->|current state| API[api<br/>FastAPI on 127.0.0.1]
  SES -->|report data| API
  API -->|WebSocket, MJPEG, JSON| WEB[frontend<br/>React]
```

## Modules
| Module | Responsibility | Must not |
|---|---|---|
| `source/` | Give frames with timestamps, from a camera or a file | Know about faces or phones |
| `perception/` | Turn a frame into `Signals` | Decide what counts as distraction |
| `focus/` | Calibrate, apply the rules, hold the current state | See images, or know about the web |
| `pomodoro/` | Track study and break periods | Know about the camera |
| `alerts/` | Speak and notify, without blocking | Decide when to alert |
| `sessions/` | Write the log and compute the report | Change the state |
| `api/` | Pass data between the backend and the page | Hold thresholds or rules |
| `pipeline.py` | Connect the modules in order | Hold rules of its own |

Because `focus/` receives only numbers, its rules can be tested without a camera. Because `source/` accepts a file, the evaluation uses the same path as real life.

## Folders
```
backend/
  __main__.py      starts the server
  preview.py       developer window for milestones 1 to 11
  pipeline.py
  settings.py      every threshold in the contract
  signals.py       the Signals dataclass
  source/  perception/  focus/  pomodoro/  alerts/  sessions/  api/
frontend/          React + Vite
evaluation/        runner, labels, results (clips are ignored by Git)
tests/
models/            downloaded, ignored by Git
data/              calibration and session JSON, ignored by Git
docs/
```
Create each folder in the milestone that needs it, not before.

## Lines of work at runtime
- **Camera thread:** read a frame, run perception, update the state.
- **Voice thread:** takes messages from a queue. If a message takes 3 seconds, the camera carries on (ADR 0023).
- **Web server:** reads the latest state and never waits for the camera.

The page is usually hidden behind the PDF, so alerts come from the backend as Ubuntu notifications and voice, not from the page.

## States
`focused`, `drowsy`, `looking_away`, `phone`, `absent`, `planned_break`, `unplanned_break`, `paused`

```mermaid
stateDiagram-v2
  [*] --> focused
  focused --> drowsy: eyes closed 2 s
  focused --> looking_away: head outside range 4 s
  focused --> phone: phone visible 3 s
  focused --> absent: no face 5 s
  drowsy --> focused: condition ends
  looking_away --> focused: condition ends
  phone --> focused: condition ends
  absent --> focused: face returns
  absent --> unplanned_break: no face 60 s
  unplanned_break --> focused: face returns
  focused --> planned_break: study time ends
  planned_break --> focused: break ends
```
The study period can also end from any distraction state. A lost camera moves any state to `paused`. Priority between conditions is open question Q1 in the contract.

`focused` is an internal name. In the interface, write "no distraction seen".

## Data model
One file per session: `data/sessions/<session_id>.json`

```json
{
  "session_id": "2026-12-28T18-05-00",
  "started_at": "2026-12-28T18:05:00+02:00",
  "ended_at": "2026-12-28T18:35:00+02:00",
  "settings": { "focus_minutes": 25, "break_minutes": 5 },
  "calibration": {
    "yaw_range_deg": [-18.0, 17.0],
    "pitch_range_deg": [-14.0, 9.0],
    "eye_closed_limit": 0.52
  },
  "periods": [
    { "kind": "study", "start_s": 0, "end_s": 1500 },
    { "kind": "planned_break", "start_s": 1500, "end_s": 1800 }
  ],
  "observations": [
    { "id": "o1", "kind": "eyes_closed", "start_s": 312.4, "end_s": 315.1 }
  ],
  "inferences": [
    { "id": "i1", "state": "drowsy", "from": ["o1"], "start_s": 314.4, "end_s": 315.1, "false_alarm": false }
  ],
  "alerts": [ { "time_s": 314.5, "inference": "i1" } ]
}
```
The values are examples. `observations` is what was measured, and `inferences` is what the rules concluded (ADR 0027).
- Observation kinds: `eyes_closed`, `head_outside_range`, `phone_visible`, `face_missing`.
- Period kinds: `study`, `planned_break`, `unplanned_break`, `paused`.

**Report numbers**
- *Time without observed distraction* = study time minus inferred distraction time, leaving out false alarms. Breaks and pauses are not study time.
- *Longest stretch* = longest part of a study period with no inferred distraction.

## API
Base address `http://127.0.0.1:8000`. Added step by step.

| Method and path | Request | Response | Added in |
|---|---|---|---|
| `GET /api/health` | none | `{status, fps}` | M12 |
| `WS /api/state` | none | State, period, seconds left, latest alert | M12 |
| `GET /api/video` | none | MJPEG stream with face points | M12 |
| `POST /api/session/false-alarm` | none | Updated event, or 409 if there is nothing to mark | M13 |
| `POST /api/calibration` | none | Result, or the reason to repeat | M14 |
| `POST /api/session` | `{focus_minutes, break_minutes}` | `{session_id}` | M14 |
| `POST /api/session/stop` | none | `{session_id}` | M14 |
| `GET /api/sessions` | none | List of finished sessions | M15 |
| `GET /api/sessions/{id}/report` | none | Report numbers and timeline | M15 |

## Security and privacy
- Listen on `127.0.0.1` only. There are no accounts, because there is one local user.
- Any website open in the same browser can try to reach a local server. Check the `Host` and `Origin` headers on every route, including the WebSocket and the video, and accept only the app's own addresses.
- Accept only session ids in the expected format, so that a path cannot reach other files.
- Never write frames to disk.

## Frontend
React with Vite, in plain JavaScript. Three screens:
1. **Setup:** study and break lengths, then calibration.
2. **Session:** video, state, countdown, "I was focused" button.
3. **Report:** timeline and numbers.

In development, Vite forwards `/api` to the backend. In M17 FastAPI serves the built page, so one command starts everything.

## Install notes
- FastAPI needs Python 3.11 or newer.
- MediaPipe installs `opencv-contrib-python` and Ultralytics installs `opencv-python`. Both provide the same `cv2` module. Keep them on the same version, and check in M6 that the preview still works.
- By default, PyTorch on Linux downloads large GPU packages. Install the CPU build first, following <https://pytorch.org/get-started/locally/>.
- pyttsx3 uses espeak on Linux, which may need `sudo apt install espeak-ng`.

## Errors and logs
- Expected problems, such as a missing camera, become a clear state and message. They never crash the app.
- Unexpected errors are logged to the terminal with the module name. Do not hide them with an empty `except`.
- Log FPS once every 10 seconds. Never log frames.

## Deployment
None. It runs on the owner's Ubuntu laptop. The public result is the repository and a demo video.
