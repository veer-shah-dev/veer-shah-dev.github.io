---
layout: page
title: Sentinel AI — Computer Vision Security System
description: A computer-vision security system that watches a live webcam feed and raises alerts. Work in progress.
img: assets/img/projects/sentinel-ai.jpg
importance: 1
category: Artificial Intelligence & Computer Vision
giscus_comments: false
---

**Status: work in progress.** [Source code on GitHub](https://github.com/veer-shah-dev/Sentinel-AI)

## Overview

**Sentinel AI** watches a live webcam feed, detects people and possible threats, and sends alerts to a web dashboard as they happen. I'm building it as a tested portfolio project, and I'll record here which parts work and which are still being tested.

---

## What works and what's being tested

| Feature                                     | Status                       |
| ------------------------------------------- | ---------------------------- |
| Live webcam preview in the browser          | Tested on my laptop          |
| Alert when a person is detected             | Tested on my laptop          |
| Weapon detection (YOLOv8)                   | In the code, being tested    |
| Eye-contact check (MediaPipe)               | In the code, being tested    |
| Camera-cover (tamper) detection             | In the code, being tested    |
| Live alerts to a Flask dashboard (SSE)      | In the code                  |

---

## Tech stack

- **Computer vision:** Python, OpenCV, YOLOv8 (Ultralytics), MediaPipe
- **Backend and dashboard:** Flask, Server-Sent Events (SSE)
