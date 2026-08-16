# SonarSight

SonarSight is an offline spatial obstacle-awareness prototype by team Hello World Print.

The idea is simple: use a camera to identify a small set of clearly visible obstacles, decide whether they are left, right, or ahead, and communicate the warning through short spatial audio cues. Optional voice questions are handled separately from the real-time warning loop.

## Hackathon MVP

- Camera input from a phone or laptop webcam
- Lightweight local object detection
- Tracking and latest-only frame handling
- Deterministic side and urgency logic
- Short left/right/center audio cues
- Optional push-to-talk questions and spoken responses
- No cloud dependency for the core demo

This is a prototype for a controlled demonstration, not a replacement for a cane, guide dog, or certified mobility aid.

## Team

Hello World Print

- Aditya
- Daksh
- Parth
- Ritesh

## Planned architecture

```text
Camera -> Detector -> Tracker -> Risk engine -> Cue planner -> Audio output
                                      |
                             Push-to-talk Q&A
```

The Q&A path must never decide whether an obstacle is dangerous. It only summarizes structured state or handles simple commands such as repeat, pause, and calibrate.

## Status

The presentation draft is prepared. The working application will be built and tested as an original hackathon prototype.
