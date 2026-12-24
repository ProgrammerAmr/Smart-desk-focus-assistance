# Glossary

| Term | Meaning |
|---|---|
| Acceptance criterion (AC) | A condition you can test and answer with pass or fail. |
| ADR | Architecture Decision Record: a short note on one decision and why it was made. |
| API | The agreed way one program asks another for data or actions. |
| Backend | The Python part: camera, AI, rules, files. |
| Baseline | Your own normal values, measured during calibration. |
| Blendshapes | 52 scores from 0 to 1 that MediaPipe gives for facial expressions. We use `eyeBlinkLeft` and `eyeBlinkRight`. |
| Branch | A side copy of the code where a milestone is built before it joins the main copy. |
| Calibration | Measuring your own normal before judging you, like setting a scale to zero. |
| Component | One independent piece of a React screen. |
| Confidence | How sure a model is about a detection, from 0 to 1. |
| Cooldown | A quiet period after an alert so it does not repeat immediately. |
| Diff | The exact lines that changed in the code. |
| Effect | React code that connects a component to something outside the screen, such as a WebSocket. |
| Endpoint | One address in an API that does one thing. |
| False positive | An alarm when nothing is wrong. |
| FPS | Frames per second: how many images are processed each second. |
| Frame | One image from the video. It is a table of colour numbers. |
| Frontend | The part that runs in the browser. |
| Head pose | The direction of the head, as angles. Yaw is left and right, pitch is up and down. |
| Inference (in the log) | What the rules concluded, such as "drowsy". |
| Landmarks | 478 points that MediaPipe places on the face. |
| Merge | Joining a branch into the main copy. |
| MJPEG | A simple video stream: JPEG images sent one after another. |
| Modular monolith | One program, run with one command, divided inside into modules with clear borders. |
| Observation (in the log) | What was measured, such as "eyes closed for 2.4 seconds". |
| NMS | Non-maximum suppression: removing duplicate boxes drawn around the same object. |
| Pretrained model | A model already trained by someone else, used as it is. |
| Props | Data passed into a React component from outside. |
| Separation of concerns | Each part has one responsibility, so a change stays in one place. |
| State (React) | Data that changes and makes the screen redraw. |
| State machine | A program that is always in exactly one state and moves between states by clear rules, like a traffic light. |
| Thread | A line of work that runs beside another in the same program. |
| Threshold | The limit after which a rule applies. |
| WebSocket | An open connection that lets the backend push updates to the browser. |
| YOLO | A fast model that finds objects in an image and draws boxes around them. |
