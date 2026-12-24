# Product contract

Locked on 2026-12-24. Changes need a new ADR.

## Problem
A university student studies PDFs on a laptop and drifts off: they pick up the phone, get sleepy, look away or walk off. Time is lost before they return, and they have no picture of how often it happens.

## User
One student who runs the app on their own laptop, by choice, to help themselves. The first user is the owner.

## Promise
The app helps you **get back** to studying and shows you your pattern. It does not prevent distraction, and it does not claim to measure concentration.

## User flow
1. Open the page and choose the study and break lengths.
2. Calibrate: look at the four screen corners, then close your eyes briefly.
3. Study. The app watches and alerts.
4. Take the planned break. Nothing is flagged.
5. Repeat, then end the session.
6. Read the report.

## Features
| Feature | Input | Output |
|---|---|---|
| Calibration | Frames while the user follows prompts | Personal head range and eye limit |
| Drowsiness | Eye-closed score over time | `drowsy` state |
| Looking away | Head angles compared with the personal range | `looking_away` state |
| Phone | Frames | `phone` state |
| Absence | Whether a face is visible | `absent` state, then an unplanned break |
| Alerts | State changes | Voice and Ubuntu notification |
| Pomodoro | Study and break minutes | Current period and time left |
| Session log | Measurements, states, alerts | One JSON file per session |
| Report | The JSON file | Timeline and numbers |

## Agreed numbers
Starting values. They live in one settings file and may be tuned with evidence from milestone 16.

| Rule | Value |
|---|---|
| Eyes closed before an alert | 2 s |
| Head outside the screen range before an alert | 4 s |
| Phone in view before an alert | 3 s |
| First absence alert | 5 s |
| Repeat absence alert | every 15 s |
| Absence becomes an unplanned break | 60 s |
| Same alert may repeat (except absence) | not before 20 s |
| Calibration length | under 20 s |
| Processing speed on the owner's laptop | at least 15 FPS |
| Alert delay after a condition is met | under 1 s |

## Acceptance criteria

**Calibration**
- **AC-1** Given a visible face and good light, when the user follows the prompts, then calibration finishes in under 20 seconds.
- **AC-2** Given no visible face during a step, when the step ends, then the app asks to repeat it and saves nothing.
- **AC-3** Given values that look wrong (for example, almost no difference between open and closed eyes), when calibration ends, then the app explains the problem and asks to repeat.

**Drowsiness**
- **AC-4** Given a study period, when the eyes stay closed for 2 seconds, then a drowsy alert is raised.
- **AC-5** Given a study period, when the user blinks normally (under half a second), then no alert is raised.

**Looking away**
- **AC-6** Given a study period, when the head stays outside the calibrated range for 4 seconds, then a looking-away alert is raised.
- **AC-7** Given a study period, when the user reads near any corner of the screen, then no looking-away or drowsy alert is raised.
- **AC-8** Given a study period, when the user glances away for less than 4 seconds, then no alert is raised.

**Phone**
- **AC-9** Given a study period, when a phone is visible for 3 seconds, held or lying on the desk, then a phone alert is raised.

**Absence**
- **AC-10** Given a study period, when no face is visible, then alerts are raised at 5, 20, 35 and 50 seconds.
- **AC-11** Given the user has been absent for 60 seconds, then alerts stop, the study timer pauses, and an unplanned break is recorded.
- **AC-12** Given an unplanned break, when the face returns, then the session resumes by itself.
- **AC-13** Given a planned break, when the user leaves or does anything else, then no alert is raised.

**Alerts**
- **AC-14** Given an alert, then a voice message plays and an Ubuntu notification appears, even when the web page is hidden.
- **AC-15** Given a voice message is playing, then camera processing continues.
- **AC-16** Given the same condition continues, then the same alert is not repeated within 20 seconds. Absence follows AC-10 instead.
- **AC-17** Given an alert was wrong, when the user presses "I was focused", then the event leaves the distraction numbers and is counted as a false alarm.

**Pomodoro**
- **AC-18** Given a new session, then the user sets both the study and break lengths.
- **AC-19** Given a running session, then the app announces the start and end of every period.

**Live screen**
- **AC-20** Given a running session, then the page shows the camera, face points, current state and time left.

**Session log and report**
- **AC-21** Given a finished session, then one readable JSON file exists, and it keeps measurements separate from conclusions.
- **AC-22** Given a finished session, then the report shows a timeline, the count of each distraction, the longest stretch without one, and the time without observed distraction.
- **AC-23** Given planned and unplanned breaks, then the report shows them separately.

**Privacy and robustness**
- **AC-24** Given any session, then no image or video is written to disk.
- **AC-25** Given the camera is disconnected or in use by another program, then the app shows a clear message and pauses.
- **AC-26** Given weak light makes the face disappear, then the app reports weak light and does not record absence.
- **AC-27** Given several faces, then only the largest is followed.

**Speed**
- **AC-28** Given the owner's laptop without a GPU, then processing runs at 15 FPS or more.
- **AC-29** Given a condition is met, then its alert starts in under 1 second.

## Success metrics
- Phone detected correctly in at least **85%** of about 20 labelled attempts.
- At most **1 false alarm** in a normal 25-minute session with calibration.
- The same clips run with and without calibration, and both numbers are published.
- Results for the other detections are reported as they are. No target was agreed for them.

## Stretch (only after milestone 17)
- Notice Facebook, Instagram or TikTok in the open window. This needs no AI, but may be limited on Wayland.
- A more natural voice.
- An LLM coach that comments on the report.

## Non-goals
Parent or employer monitoring, paper-book mode, Windows or macOS, accounts, cloud hosting, a mobile app, training a model, and saving video.

## Open questions
These were not discussed during planning. Each has a suggested default to confirm in the milestone named.

| # | Question | Suggested default | Decide in |
|---|---|---|---|
| Q1 | Two conditions at once: which one wins? | absent, then phone, then drowsy, then looking away. Looking down at a phone also lowers the eyelids, so phone goes before drowsy. | M8 |
| Q2 | A signal flickers for a moment. Does the timer restart? | Ignore gaps shorter than 0.5 s | M8 |
| Q3 | How much space to add around the calibrated head range? | Start with 5 degrees and tune in M16 | M7 |
| Q4 | Which chart tool for the report? | Plain HTML and CSS bars, no library | M15 |
| Q5 | How long are session files kept? | Until the user deletes them | M11 |
| Q6 | Calibrate before every session, or reuse the last result? | Every session, because the chair and laptop move. Keep the latest result in `data/calibration.json`. | M7 |
