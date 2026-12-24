# Roadmap

17 milestones. **Each one does exactly one thing.** Total estimate: about 29 hours in 14 days, or roughly 2 hours a day. These are planning guesses. Write the real time in `docs/progress.md`.

If time runs short, simplify how the screens look. Do not drop the evaluation or the explanation gate.

| # | Milestone | You finish when you | Needs | Hours |
|---|---|---|---|---|
| 1 | [Camera](#m1) | see yourself in a window | none | 1.5 |
| 2 | [Face points](#m2) | see points following your face | M1 | 1.5 |
| 3 | [Eye closure](#m3) | see a number rise when you close your eyes | M2 | 1 |
| 4 | [Head direction](#m4) | see numbers change when you turn | M2 | 1.5 |
| 5 | [Absence](#m5) | see a counter start when you leave | M2 | 1 |
| 6 | [Phone](#m6) | see a box around the phone | M1 | 2 |
| 7 | [Calibration](#m7) | have your own limits saved | M3, M4 | 2 |
| 8 | [Focus engine](#m8) | see the right state | M5, M6, M7 | 2.5 |
| 9 | [Pomodoro](#m9) | see periods switch by themselves | none | 1 |
| 10 | [Alerts](#m10) | hear the voice and see the notification | M8, M9 | 1.5 |
| 11 | [Session log](#m11) | can read the session file | M8, M9, M10 | 1 |
| 12 | [API](#m12) | receive the state in a browser | M8 to M11 | 2 |
| 13 | [Session screen](#m13) | see yourself live in React | M12 | 2.5 |
| 14 | [Setup screen](#m14) | start a session from the page | M7, M13 | 1.5 |
| 15 | [Report screen](#m15) | see your session drawn | M11, M13 | 2 |
| 16 | [Evaluation](#m16) | have real numbers | M7, M8 | 2.5 |
| 17 | [README and video](#m17) | are ready to post | all | 2 |

Order: first the AI and the rules, then the interface, once there is something real to show.
Milestones 1 to 9 fit in week one, and 10 to 17 in week two.

## The loop for every task
1. **Learn first.** Read the milestone's concepts and discuss them in its project thread.
2. **Branch.** `git switch -c m01-camera`
3. **Plan.** Give Claude Code the task prompt. It answers with a plan only.
4. **Review the plan** against the contract, then approve or correct it.
5. **Build** one small step.
6. **Read the diff** with `git diff`. Ask about anything unclear.
7. **Check.** Run the tests and see the result with your own eyes.
8. **Commit** when you are satisfied. Repeat from step 3 for the next task.
9. **Push the branch**, and review it in the milestone's project thread.
10. **Explanation gate.** Explain the code in your own words and answer the gate questions.
11. **Close.** Write your entry in `docs/learning-log.md`, update `docs/progress.md`, and merge.

### Prompts used in every milestone
**Build, after you approve the plan**
> The plan is approved. Do task <n> only. Stop when it is done, show the test output, and tell me in plain language what changed, why, how I can check it, and any risk. Do not commit.

**Explain**
> Explain this diff to me as a learner. Follow one frame, or one piece of data, from start to end. Name each file it passes through and what that file does. Then ask me one question to check my understanding.

**Challenge**
> Act as a strict reviewer. Compare this diff with the milestone in docs/roadmap.md, the related acceptance criteria and the module rules in CLAUDE.md. List anything missing, extra or risky. Do not change any file.

### Review checklist for every milestone
- [ ] Does it match the contract and the milestone, with nothing extra?
- [ ] Can I say what every changed file does?
- [ ] Was a dependency added? Do I know why?
- [ ] Was a test deleted or weakened?
- [ ] Did it touch files outside the task?
- [ ] Are the module rules in `CLAUDE.md` still respected?
- [ ] Did I see it work myself?

### Red flags
The agent changes the scope silently, adds a library without asking, hides errors, writes secrets into the code, says "done" without showing tests, or gives an explanation you cannot repeat.

---

<a id="m1"></a>

## M1. Camera

**The one thing:** See yourself in a window, from the camera or from a video file.  
**Needs:** none. **Estimate:** 1.5 h. **Branch:** `m01-camera`

**Learn first**
- **Frame:** one image, stored as a table of colour numbers.
- **FPS:** how many frames are handled each second.
- **Timestamp:** the time a frame was taken. All later rules measure seconds with it.

**Agent tasks**

1. **Setup**
   > Read CLAUDE.md, then milestone 1 in docs/roadmap.md and the documents it refers to. Task 1: Create the Python project with a virtual environment, `requirements.txt` and pytest. Nothing else. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Source**
   > Read CLAUDE.md, then milestone 1 in docs/roadmap.md and the documents it refers to. Task 2: Build `backend/source/` so a camera and a video file give the same thing: a frame and its timestamp. Handle a missing or busy camera with a clear message. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

3. **Preview**
   > Read CLAUDE.md, then milestone 1 in docs/roadmap.md and the documents it refers to. Task 3: Build `backend/preview.py`: show the frames and the measured FPS in a window. Test the file source with a tiny generated clip. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] The window shows the camera, and `--source clip.mp4` shows a file.
- [ ] Unplugging the camera gives a clear message, not a crash (AC-25, message only).
- [ ] The FPS is written in `docs/progress.md`.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- What happens if the camera is missing, and which line handles it?
- Why does a frame carry a timestamp when we could count frames?

---

<a id="m2"></a>

## M2. Face points

**The one thing:** Draw MediaPipe's points on your face.  
**Needs:** M1. **Estimate:** 1.5 h. **Branch:** `m02-face-points`

**Learn first**
- **Pretrained model:** trained by someone else, used as it is.
- **Landmarks:** 478 points placed on the face.
- **Confidence:** how sure the model is, from 0 to 1.

**Agent tasks**

1. **Model**
   > Read CLAUDE.md, then milestone 2 in docs/roadmap.md and the documents it refers to. Task 1: Download the Face Landmarker model into `models/` with a small script, and make sure Git ignores it. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Perception**
   > Read CLAUDE.md, then milestone 2 in docs/roadmap.md and the documents it refers to. Task 2: Build the face part of `backend/perception/` in VIDEO mode. Return the points of the largest face, or nothing. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

3. **Drawing**
   > Read CLAUDE.md, then milestone 2 in docs/roadmap.md and the documents it refers to. Task 3: Draw the points in the preview. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] The points follow the face smoothly.
- [ ] With two people in view, the larger face is followed (AC-27).
- [ ] With no face, the preview keeps running.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- What goes into the model and what comes out?
- How do we choose one face out of two?

---

<a id="m3"></a>

## M3. Eye closure

**The one thing:** One number that rises when you close your eyes.  
**Needs:** M2. **Estimate:** 1 h. **Branch:** `m03-eye-closure`

**Learn first**
- **Blendshapes:** 52 ready-made scores for facial expressions.
- **Score, not decision:** 0.7 is a measurement. It does not say you are sleepy.

**Agent tasks**

1. **Signal**
   > Read CLAUDE.md, then milestone 3 in docs/roadmap.md and the documents it refers to. Task 1: Create `backend/signals.py` with the `eye_closed_score` and `face_visible` fields, and fill them from `eyeBlinkLeft` and `eyeBlinkRight`. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Display**
   > Read CLAUDE.md, then milestone 3 in docs/roadmap.md and the documents it refers to. Task 2: Show the score in the preview as a number and a bar. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] The number is low with open eyes and high with closed eyes.
- [ ] Write down three values: normal, closed, and reading the last line of the screen.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Where does the number come from, and what can we not explain about it?
- Why might it rise when you read the bottom of the screen?

---

<a id="m4"></a>

## M4. Head direction

**The one thing:** Two numbers that change when you turn your head.  
**Needs:** M2. **Estimate:** 1.5 h. **Branch:** `m04-head-direction`

**Learn first**
- **Yaw and pitch:** left and right, up and down.
- **Transformation matrix:** 16 numbers that describe the position and rotation of the head. We only read two angles from it.

**Agent tasks**

1. **Angles**
   > Read CLAUDE.md, then milestone 4 in docs/roadmap.md and the documents it refers to. Task 1: Compute yaw and pitch from MediaPipe's matrix and add them to `Signals`. Test the maths with known rotations. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Display**
   > Read CLAUDE.md, then milestone 4 in docs/roadmap.md and the documents it refers to. Task 2: Show both angles in the preview. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] Turning left and right changes yaw. Looking up and down changes pitch.
- [ ] The unit tests pass.
- [ ] Write down the values at the four screen corners.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Which number changes when you look at the ceiling?
- Why can a glance with only the eyes be missed?

---

<a id="m5"></a>

## M5. Absence

**The one thing:** A seconds counter that starts when your face disappears.  
**Needs:** M2. **Estimate:** 1 h. **Branch:** `m05-absence`

**Learn first**
- **Duration from timestamps:** counting frames gives wrong seconds when the speed changes.
- **Brightness:** the average light of the image, which tells weak light from an empty chair.

**Agent tasks**

1. **Timer**
   > Read CLAUDE.md, then milestone 5 in docs/roadmap.md and the documents it refers to. Task 1: Add `brightness` to `Signals`, and compute seconds since the last visible face using timestamps. Test it with uneven frame timing. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Display**
   > Read CLAUDE.md, then milestone 5 in docs/roadmap.md and the documents it refers to. Task 2: Show the counter in the preview, and show 'weak light' when the image is too dark. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] The counter matches a stopwatch.
- [ ] It returns to zero when the face returns.
- [ ] Covering the lens shows weak light, not absence (AC-26, display only).
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- What goes wrong if we count 75 frames and call it 5 seconds?
- How do we tell a dark room from an empty chair?

---

<a id="m6"></a>

## M6. Phone

**The one thing:** A box around the phone.  
**Needs:** M1. **Estimate:** 2 h. **Branch:** `m06-phone`

**Learn first**
- **Object detection:** find what is in the image and where.
- **Class:** the kind of object. Phone is number 67 in this model.
- **Sampling:** checking every few frames, because a phone does not vanish in a fraction of a second.

**Agent tasks**

1. **Install**
   > Read CLAUDE.md, then milestone 6 in docs/roadmap.md and the documents it refers to. Task 1: Install the CPU build of PyTorch, then Ultralytics. Check that the OpenCV packages still work together, and explain what was installed. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Detection**
   > Read CLAUDE.md, then milestone 6 in docs/roadmap.md and the documents it refers to. Task 2: Add phone detection to `backend/perception/` with YOLO26n, class 67 only, every 5th frame. Fill the phone fields in `Signals`. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

3. **Display**
   > Read CLAUDE.md, then milestone 6 in docs/roadmap.md and the documents it refers to. Task 3: Draw the box and confidence in the preview, and show the FPS before and after. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] A box appears around the phone at several angles.
- [ ] The FPS before and after is written in `docs/progress.md`.
- [ ] If the FPS is under 15, the next step is agreed before moving on (AC-28).
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Why not run YOLO on every frame?
- What does a confidence of 0.5 mean, and what happens if we raise it?

---

<a id="m7"></a>

## M7. Calibration

**The one thing:** The app learns your screen range and your eyes, and saves them.  
**Needs:** M3, M4. **Estimate:** 2 h. **Branch:** `m07-calibration`

**Learn first**
- **Baseline:** your own normal values.
- **Margin:** a little extra room so a tiny movement is not a mistake.
- **Sanity check:** refusing results that make no sense.

**Agent tasks**

1. **Logic**
   > Read CLAUDE.md, then milestone 7 in docs/roadmap.md and the documents it refers to. Task 1: Build the calibration logic in `backend/focus/`: it takes `Signals` for each step and returns the head range and eye limit. No camera code inside. Test it with made-up signals. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Checks**
   > Read CLAUDE.md, then milestone 7 in docs/roadmap.md and the documents it refers to. Task 2: Add the checks: a missing face, a missing corner, or open and closed eyes that look too similar must ask for a repeat. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

3. **Guide**
   > Read CLAUDE.md, then milestone 7 in docs/roadmap.md and the documents it refers to. Task 3: Guide the steps in the preview, with a beep at the start and end of the eyes-closed step. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] It finishes in under 20 seconds (AC-1).
- [ ] A bad attempt is refused with a reason (AC-2, AC-3).
- [ ] Reading the last line stays inside your limits.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Why is the eye limit personal?
- What would go wrong if you calibrated while sleepy?

---

<a id="m8"></a>

## M8. Focus engine

**The one thing:** The state changes correctly: drowsy, looking away, phone, absent.  
**Needs:** M5, M6, M7. **Estimate:** 2.5 h. **Branch:** `m08-focus-engine`

**Learn first**
- **State machine:** always in exactly one state, with clear rules for moving, like a traffic light.
- **Pure logic:** same input, same result, with no camera needed, so it is easy to test.

**Agent tasks**

1. **Rules**
   > Read CLAUDE.md, then milestone 8 in docs/roadmap.md and the documents it refers to. Task 1: First, list the states, the rules and the answers to open questions Q1 and Q2 as a table. No code. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Engine**
   > Read CLAUDE.md, then milestone 8 in docs/roadmap.md and the documents it refers to. Task 2: Build the engine in `backend/focus/`. It takes `Signals`, the calibration and the current period, and returns a state and events. Write the tests from AC-4 to AC-13. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

3. **Border**
   > Read CLAUDE.md, then milestone 8 in docs/roadmap.md and the documents it refers to. Task 3: Add a test that fails if `focus/` imports a module it is not allowed to. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

4. **Display**
   > Read CLAUDE.md, then milestone 8 in docs/roadmap.md and the documents it refers to. Task 4: Show the state in the preview. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] Tests cover AC-4 to AC-13, including the moments just before and just after each limit.
- [ ] Q1 and Q2 are answered in an ADR.
- [ ] Acting out each case in front of the camera gives the right state.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- You pick up the phone and look down at it. Walk through what happens, step by step.
- Why can this module be tested without a camera?

---

<a id="m9"></a>

## M9. Pomodoro

**The one thing:** Study and break periods switch by themselves.  
**Needs:** none. **Estimate:** 1 h. **Branch:** `m09-pomodoro`

**Learn first**
- **Independent module:** it knows the time and nothing about the camera.
- **Passing time in:** giving the clock to the code lets a test run 25 minutes in a moment.

**Agent tasks**

1. **Timer**
   > Read CLAUDE.md, then milestone 9 in docs/roadmap.md and the documents it refers to. Task 1: Build `backend/pomodoro/`: it takes the two lengths and the current time, and returns the period and the time left. Support pausing. Test a whole cycle without waiting. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Connect**
   > Read CLAUDE.md, then milestone 9 in docs/roadmap.md and the documents it refers to. Task 2: Connect it to the engine and the preview. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] Both lengths can be set (AC-18).
- [ ] Leaving during a planned break raises nothing (AC-13).
- [ ] The timer stops during an unplanned break and carries on after it (AC-11, AC-12).
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- How does the test check 25 minutes without waiting 25 minutes?
- What would break if the timer knew about the camera?

---

<a id="m10"></a>

## M10. Alerts

**The one thing:** Hear the voice and see the Ubuntu notification.  
**Needs:** M8, M9. **Estimate:** 1.5 h. **Branch:** `m10-alerts`

**Learn first**
- **Thread:** a second line of work running beside the first.
- **Queue:** a line where messages wait their turn.
- **Cooldown:** a quiet period after an alert.

**Agent tasks**

1. **Alerts**
   > Read CLAUDE.md, then milestone 10 in docs/roadmap.md and the documents it refers to. Task 1: Build `backend/alerts/`: a voice thread that reads messages from a queue, and an Ubuntu notification. If one of them fails, the app keeps running. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Timing**
   > Read CLAUDE.md, then milestone 10 in docs/roadmap.md and the documents it refers to. Task 2: Apply the cooldown and the absence schedule in `focus/`, not in `alerts/`. Test both. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

3. **Connect**
   > Read CLAUDE.md, then milestone 10 in docs/roadmap.md and the documents it refers to. Task 3: Connect it and announce each period's start and end. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] The camera keeps moving while the voice speaks (AC-15).
- [ ] The notification shows over a full-screen PDF, or the limit is written down (AC-14).
- [ ] AC-10, AC-16, AC-19 and AC-29 pass.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- What would you see if the voice ran in the same line of work as the camera?
- Why does the cooldown belong in `focus/`?

---

<a id="m11"></a>

## M11. Session log

**The one thing:** A JSON file you can read with your own eyes.  
**Needs:** M8, M9, M10. **Estimate:** 1 h. **Branch:** `m11-session-log`

**Learn first**
- **JSON:** text organised as names and values.
- **Observation and inference:** what was measured, and what we concluded from it.

**Agent tasks**

1. **Writer**
   > Read CLAUDE.md, then milestone 11 in docs/roadmap.md and the documents it refers to. Task 1: Build `backend/sessions/` to write one JSON file per session, following the data model in `docs/architecture.md`. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Safety**
   > Read CLAUDE.md, then milestone 11 in docs/roadmap.md and the documents it refers to. Task 2: Make sure a session that stops suddenly still leaves a readable file. Test it. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] Open the file and recognise your own session in it (AC-21).
- [ ] A search of the project finds no saved image or video (AC-24).
- [ ] Q5 is answered.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Show one observation and the inference made from it. Why keep both?
- What happens to the file if the laptop shuts down?

---

<a id="m12"></a>

## M12. API

**The one thing:** The browser receives the state from the backend.  
**Needs:** M8 to M11. **Estimate:** 2 h. **Branch:** `m12-api`

**Learn first**
- **Endpoint:** one address that does one thing.
- **WebSocket:** an open line, so the backend sends updates without being asked each time.
- **localhost:** this machine only.

**Agent tasks**

1. **Server**
   > Read CLAUDE.md, then milestone 12 in docs/roadmap.md and the documents it refers to. Task 1: Create the FastAPI app and `pipeline.py`, with the camera in its own thread. Add `GET /api/health`. Listen on 127.0.0.1 only. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Live data**
   > Read CLAUDE.md, then milestone 12 in docs/roadmap.md and the documents it refers to. Task 2: Add `WS /api/state` and `GET /api/video`. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

3. **Protection**
   > Read CLAUDE.md, then milestone 12 in docs/roadmap.md and the documents it refers to. Task 3: Accept only local Host and Origin headers. Test that others are refused. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] Opening `/api/video` shows the camera, and a small test page shows the state.
- [ ] A request from another origin is refused.
- [ ] There are no thresholds inside `api/`.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Follow one frame from the camera to the browser and name each module it passes.
- Why a WebSocket and not a request every second?

---

<a id="m13"></a>

## M13. Session screen

**The one thing:** Your camera and your state, live, in React.  
**Needs:** M12. **Estimate:** 2.5 h. **Branch:** `m13-session-screen`

**Learn first**
- **Component:** one independent piece of the screen.
- **Props:** data given to a component from outside.
- **State:** data that redraws the screen when it changes.
- **Effect:** code that connects to something outside, such as the WebSocket.

**Agent tasks**

1. **Project**
   > Read CLAUDE.md, then milestone 13 in docs/roadmap.md and the documents it refers to. Task 1: Create the React project with Vite in `frontend/`, and forward `/api` to the backend. Explain every file it creates. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Screen**
   > Read CLAUDE.md, then milestone 13 in docs/roadmap.md and the documents it refers to. Task 2: Build the session screen with four components: video, state, countdown and connection message. Use sample data first. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

3. **Connect**
   > Read CLAUDE.md, then milestone 13 in docs/roadmap.md and the documents it refers to. Task 3: Connect it to the WebSocket, and reconnect if the backend restarts. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

4. **Button**
   > Read CLAUDE.md, then milestone 13 in docs/roadmap.md and the documents it refers to. Task 4: Add the 'I was focused' button and its endpoint. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] AC-20 and AC-17 pass.
- [ ] Stopping the backend shows a clear message on the page.
- [ ] You can point at each part of the screen and name its component.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Point to one props value and one state value. What is the difference?
- What happens on the page when the state changes in Python?

---

<a id="m14"></a>

## M14. Setup screen

**The one thing:** Start a session from the browser.  
**Needs:** M7, M13. **Estimate:** 1.5 h. **Branch:** `m14-setup-screen`

**Learn first**
- **Form:** fields the user fills in, kept in React state.
- **POST request:** sending data that starts something.
- **Validation:** checking input in the backend too, not only on the page.

**Agent tasks**

1. **Endpoints**
   > Read CLAUDE.md, then milestone 14 in docs/roadmap.md and the documents it refers to. Task 1: Add the calibration, start and stop endpoints. Validate the lengths in the backend. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Screen**
   > Read CLAUDE.md, then milestone 14 in docs/roadmap.md and the documents it refers to. Task 2: Build the setup screen: the two lengths, then the guided calibration, then start. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] A full session starts and ends without the terminal.
- [ ] A refused calibration shows its reason (AC-2, AC-3).
- [ ] Zero or negative lengths are refused.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- What travels from the page to the backend when you press Start?
- Why validate in the backend if the page already does?

---

<a id="m15"></a>

## M15. Report screen

**The one thing:** Your session, drawn from its JSON file.  
**Needs:** M11, M13. **Estimate:** 2 h. **Branch:** `m15-report-screen`

**Learn first**
- **Aggregation:** turning many events into a few numbers.
- **Honest wording:** 'time without observed distraction', not 'concentration'.

**Agent tasks**

1. **Numbers**
   > Read CLAUDE.md, then milestone 15 in docs/roadmap.md and the documents it refers to. Task 1: Compute the report numbers in `backend/sessions/`. Test them with a small session you can check by hand. Add the two endpoints. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Screen**
   > Read CLAUDE.md, then milestone 15 in docs/roadmap.md and the documents it refers to. Task 2: Build the report screen: a timeline, counts, the longest stretch, and breaks shown separately. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] AC-22 and AC-23 pass.
- [ ] Numbers worked out by hand from one JSON file match the page.
- [ ] A session with no distraction still looks right.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Work out the longest stretch by hand from the file.
- Where is the number computed, and why not in React?

---

<a id="m16"></a>

## M16. Evaluation

**The one thing:** Real numbers, with and without calibration.  
**Needs:** M7, M8. **Estimate:** 2.5 h. **Branch:** `m16-evaluation`

**Learn first**
- **Label:** your own answer about what really happened in the clip.
- **False positive and missed case:** alarmed for nothing, and stayed silent when it should not.
- **Held-out clips:** kept aside so the final number is fair.

**Agent tasks**

1. **Clips** (yours, not the agent's)
   > record and label the clips listed in `docs/ai-design.md`. The agent only checks the label format.

2. **Runner**
   > Read CLAUDE.md, then milestone 16 in docs/roadmap.md and the documents it refers to. Task 2: Build `evaluation/run.py`: send clips through the same pipeline as the camera, compare with the labels, and write a results table. Test the comparison with made-up results. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

3. **Results**
   > Read CLAUDE.md, then milestone 16 in docs/roadmap.md and the documents it refers to. Task 3: Run with and without calibration. Report every number with its number of attempts, including bad ones. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] A results table exists in `evaluation/results.md`.
- [ ] Phone detection and false alarms are compared with their targets.
- [ ] Any threshold change is explained, then checked on held-out clips.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Which wrong result surprised you, and why did it happen?
- Why is 85% from 20 attempts not a promise about other people?

---

<a id="m17"></a>

## M17. README and video

**The one thing:** Ready for the post.  
**Needs:** all. **Estimate:** 2 h. **Branch:** `m17-readme-and-video`

**Learn first**
- **Demo:** show the problem first, then the solution.
- **Honest claims:** every number has its conditions beside it.

**Agent tasks**

1. **README**
   > Read CLAUDE.md, then milestone 17 in docs/roadmap.md and the documents it refers to. Task 1: Let FastAPI serve the built page so one command starts the app. Then write the README setup, results and screenshots, and test the steps in a fresh clone. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

2. **Video** (yours, not the agent's)
   > record the demo. Show a corner glance raising a false alarm without calibration, then staying silent with it. Show the calibration being learned, one phone alert, and the report.

3. **Final check**
   > Read CLAUDE.md, then milestone 17 in docs/roadmap.md and the documents it refers to. Task 3: Check the repository and its history for clips, logs, models and secrets before publishing. Give me a plan only, with no code yet. Explain each file you will create or change in plain language, and tell me about any choice I should make.

**Definition of done**
- [ ] The app runs from a fresh clone by following the README only.
- [ ] The limits are in the README.
- [ ] The video shows no private information.
- [ ] The review checklist and the explanation gate are complete.

**Explanation gate**
- Explain the whole project in one minute.
- A client asks for this for 200 employees. What do you say?

---
