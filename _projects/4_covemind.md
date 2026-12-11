---
layout: page
title: Covemind — Local-First Desktop AI Assistant
description: A private, local-first AI assistant for Windows that asks before it changes anything on your PC. Beta, formerly called "JARVIS".
img: assets/img/projects/covemind.jpg
importance: 2
category: Artificial Intelligence & Computer Vision
giscus_comments: false
---

**Status: beta (v0.9.3).** My personal solo project. Windows 10/11. Formerly developed under the codename "JARVIS".

[Project website](https://veer-shah-dev.github.io/Covemind/) · [Source code on GitHub](https://github.com/veer-shah-dev/Covemind)

---

## What it does

- **Conversation and memory:** chat with the AI model you choose; it remembers preferences and facts you share, and "forget …" removes them.
- **Everyday help:** reminders and timers, a to-do list, a daily briefing, clipboard help and email drafts.
- **Files, web and computer:** list, read, search and organise files (with undo); search and summarise web pages; open apps and control windows.

## How it stays safe

- The backend only listens on `127.0.0.1` and rejects requests from other websites.
- Anything that writes, deletes, runs code or types into other apps shows a **permission prompt** first.
- After it reads web content, actions that change something need confirmation, as a defence against prompt injection.
- API keys are stored in **Windows Credential Manager**, and every action is recorded in an **Activity** panel.

## How it's built

- **Multi-agent design:** commander, memory, operator, refiner and security agents talk through a shared agent bus.
- **Backend:** Python with FastAPI; ChromaDB for memory.
- **Desktop app:** Electron with React and Vite.
