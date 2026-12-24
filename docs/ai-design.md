# AI design

**Principle: AI sees, plain code decides.** Two pretrained models turn an image into numbers. Everything after that is ordinary code that can be read, tested and explained. Nothing is trained, and no paid AI API is used.

## What uses AI and what does not
| Task | How | AI |
|---|---|---|
| Find the face and eyes | MediaPipe Face Landmarker | Yes |
| Find a phone | YOLO26n, COCO class 67 `cell phone` | Yes |
| Eyes closed or a blink | Blendshape score, personal limit, time | No |
| Looking away | Head angles, personal range, time | No |
| Absence | No face, time | No |
| Which state are we in | State machine | No |
| Report | Arithmetic on the log | No |

## Models

### MediaPipe Face Landmarker
- Model file: `face_landmarker.task` (about 3.8 MB), stored in `models/`, not committed. Download: <https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task>
- Running mode `VIDEO`. It needs increasing timestamps, which also makes test clips repeatable.
- Turn on `output_face_blendshapes` and `output_facial_transformation_matrixes`. Both are off by default.
- **Eye closure:** the average of `eyeBlinkLeft` and `eyeBlinkRight`, from 0 to 1.
- **Head direction:** yaw and pitch computed from the 4x4 transformation matrix.
- **Several faces (AC-27):** `num_faces` must be above 1 to choose the largest. MediaPipe smooths landmarks only when `num_faces` is 1, so check in M2 whether points become shaky, and discuss it if they do.
- Guide: <https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker/python>

Checked during planning in a Linux container, on one photo: the model returns 478 points, 52 scores including both blink scores, and the matrix. Accuracy was not checked.

### YOLO26n
- Weights: `yolo26n.pt`, stored in `models/`, not committed. Keep only class 67.
- Does not run on every frame. Start with every 5th frame and reuse the last answer in between. That is about 3 checks a second at 15 FPS, enough for a 3-second rule.
- Start with a confidence of 0.5 and tune it in M16.
- Fallback: `yolov8n.pt` (ADR 0016).
- Published figures from Ultralytics: 40.9 mAP and 5.49 ms on a server CPU, against 37.3 and 9.54 ms for YOLOv8n. These are not about phones or this laptop. Source: <https://docs.ultralytics.com/compare/yolo26-vs-yolov8>
- License: AGPL-3.0 (ADR 0025).

## Signals
The only thing that `focus/` ever receives:

| Field | Type | Meaning |
|---|---|---|
| `timestamp_s` | float | Time of the frame, from the camera clock or the clip |
| `face_visible` | bool | A face was found |
| `eye_closed_score` | float or none | 0 open, 1 closed |
| `head_yaw_deg` | float or none | Left and right |
| `head_pitch_deg` | float or none | Up and down |
| `phone_visible` | bool | Result of the latest phone check |
| `phone_confidence` | float | 0 to 1 |
| `brightness` | float | Average image brightness, 0 to 255 |

## Calibration
| Step | Measures | Used for |
|---|---|---|
| Look at each of the four corners | Range of yaw and pitch, and the eye score while looking down | Personal screen range |
| Eyes open, normal look | Open-eye score | Eye limit |
| Eyes closed for 2 seconds | Closed-eye score | Eye limit |

- The eye limit sits between the closed score and the **highest open score**, including the bottom corners. Eyelids drop while reading the last line, and that must not look like sleep.
- A sound marks the start and end of the eyes-closed step, because the user cannot see the screen then.
- Reject the result and ask again if the open and closed scores are too close, a corner is missing, or the face disappeared. This also guards against calibrating while sleepy (AC-3).
- "Without calibration" in the evaluation means fixed default limits, written down before the test is run.

## Evaluation (M16)
The owner records and labels the clips. They stay on the laptop.

| Clip | Should alert |
|---|---|
| Calibration: the four corners, eyes open, eyes closed. Record one in every recording session. | Not scored |
| Head turned away for more than 4 seconds | Yes |
| Phone, at different angles, about 20 attempts in total | Yes |
| Eyes closed for more than 2 seconds | Yes |
| Leaving the desk | Yes |
| Reading near all four corners, mostly the bottom | No |
| Normal blinks and quick glances | No |
| Holding a phone-like object, such as a remote or calculator | No |
| A normal 25-minute study session | No |

**Labels:** one CSV per clip with `start_s,end_s,kind`. An empty file means nothing should be flagged.

**Method:** run every clip twice, with and without calibration, through the same code the camera uses.

**Report:**
- Phone detection rate. Pass: at least 85%.
- False alarms in the 25-minute session. Pass: at most 1 with calibration.
- False alarms with and without calibration, side by side.
- Detection rate for the other three, with no pass mark.
- Number of attempts beside every percentage.

**Be honest about it:** one person, one room, one laptop, few clips. Do not tune on a clip and then report that same clip as proof. Keep some clips aside for the final run.

## Failure handling
| Situation | What the app does |
|---|---|
| Camera missing, unplugged or busy | Clear message, pause, no crash |
| Weak light and the face disappears | Say the light is weak, do not record absence |
| Several faces | Follow the largest |
| One wrong frame | No alert, because every rule needs a condition to last |
| A wrong alert | "I was focused" removes it and counts it as a false alarm |
| Phone model fails to load | Say that phone detection is off and keep the rest running |

## Known limits
- Looking at the screen is not the same as concentrating.
- Distraction on the screen itself is not seen.
- Head direction is used, not gaze. A glance made only with the eyes can be missed.
- Paper books count as looking away.
- Weak light, reflections on glasses and unusual angles can reduce accuracy.

## Speed and cost
- Budget: about 66 ms per frame for 15 FPS, including drawing.
- Measure the speed from M1 onwards and write it in `docs/progress.md`. If it falls short, run the phone check less often, then shrink the image.
- AI cost per use: zero. Everything runs on the laptop.

## Privacy
Frames stay in memory and are thrown away. The log holds times, states and numbers only.
