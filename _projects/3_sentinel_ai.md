---
layout: page
title: Sentinel AI v1.0 — Local Video Monitoring
description: A CPU-only app that monitors a live camera or uploaded videos, detects people, applies zone rules and saves alerts for human review.
img: assets/img/projects/sentinel-ai.jpg
importance: 1
category: Artificial Intelligence & Computer Vision
giscus_comments: false
---

**Status: v1.0 (December 2026), runs locally on a Windows laptop.**

## How it started

Sentinel AI began as a **team project at Innovation Village**. That team version is the code on [GitHub](https://github.com/veer-shah-dev/Sentinel-AI). I then took the project further on my own, with AI-assisted coding, and built v1.0. v1.0 hasn't been published on GitHub yet.

---

## What v1.0 does

- **Live camera:** watches one camera stream (my laptop webcam, published over RTSP with VLC). A separate capture process keeps the newest frame, so analysis stays current, and it reconnects automatically after an outage.
- **Uploaded videos:** analyses a video file and shows a timeline of events.
- **Detection and rules:** a pretrained YOLOv8n model finds people. Time-based rules turn detections into events: someone present, someone entering a marked zone, a crowd, or an empty scene.
- **Human review:** live events are saved with a screenshot in a SQLite database and pushed to the dashboard in real time (Server-Sent Events). A reviewer marks each one as correct, false or unsure, and the history survives a restart.

## Testing I did myself

I ran a **30-minute test with a physical webcam** over RTSP and cut the video source on purpose halfway through. The same session recovered on its own and kept analysing, averaging **1.70 analysed frames per second** across the whole window, downtime included.

## Limits I'm honest about

- It was measured on **one laptop** (Intel i5, CPU only), running one camera or one video at a time.
- After the outage, it took about **65 seconds** to start analysing again.
- **Weapon detection is experimental and switched off by default.** On ordinary footage it gave many false alerts, and the source of that model isn't known, so it isn't part of v1.0's main features.
- It uses **pretrained models**. The work in this project is the pipeline, the event rules, the review workflow and the testing, not training a new model.

---

## Tech stack

- **Computer vision:** Python, OpenCV, YOLOv8n (Ultralytics)
- **App and dashboard:** Flask, Server-Sent Events, SQLite
- **Video input:** RTSP (VLC) and uploaded video files
