# Smart Desk Focus Assistant

A local web app that helps a student get back to studying after drifting off. It learns your own screen position and eyes first, so it raises fewer false alarms, and it shows you a report after each session.

> **Status: planning finished, building milestone 1.** Nothing below runs yet. See [progress](docs/progress.md).

## What it does
- **Personal calibration:** learns your screen edges and your open and closed eyes in under 20 seconds.
- **Notices four things:** eyes closed, head turned away, phone in view, nobody at the desk.
- **Alerts:** spoken message and Ubuntu notification, visible over your PDF.
- **Pomodoro:** you choose the study and break lengths. Breaks are never treated as distraction.
- **Session report:** timeline, count of each event, longest stretch without a distraction.
- **Private:** everything runs on your machine, and no image or video is saved.

## How it works
```mermaid
flowchart LR
  A[Webcam or test clip] -->|frames| B[Perception<br/>MediaPipe + YOLO26n]
  B -->|signals: numbers only| C[Focus engine<br/>calibration + rules]
  P[Pomodoro] -->|study or break| C
  C -->|state| D[React live screen]
  C -->|alert| E[Voice + notification]
  C -->|events| F[JSON log]
  F --> G[Report screen]
```
AI is used only to see. Every decision is plain code that can be read and tested.

## Setup
Written in milestone 17, when there is something to run.

## Results
Filled in from the milestone 16 evaluation: phone detection rate, and false alarms with and without calibration.

## Limits
- It measures visible signs, not concentration. You can look at the screen and daydream.
- It does not see distraction on the screen itself, such as social media.
- It follows your head, not your gaze. Glancing away with only your eyes can be missed.
- Paper books count as looking away.
- It has been tested on one person only.
- Weak light and reflections on glasses can reduce accuracy.

## Docs
[Product contract](docs/product-contract.md) · [AI design](docs/ai-design.md) · [Architecture](docs/architecture.md) · [Roadmap](docs/roadmap.md) · [Decisions](docs/adr/) · [Glossary](docs/glossary.md) · [Learning log](docs/learning-log.md)

## Environment variables
None are needed.

## License
[AGPL-3.0](LICENSE), because the project uses Ultralytics YOLO, which is released under that license.
