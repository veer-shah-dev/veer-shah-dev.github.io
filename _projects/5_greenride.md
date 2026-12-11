---
layout: page
title: GreenRide AI — Campus Carpooling
description: A free carpool web and Android app for LJ University students. Team project that I lead.
img: assets/img/projects/greenride.jpg
importance: 1
category: Web Development
giscus_comments: false
---

**Status: in progress, live demo online.** Team project; I'm the team leader and the main contributor (142 of the 210 commits as of December 2026).

[Live site](https://greenride-ai.vercel.app)

## What it does

GreenRide AI is a free carpool app for LJ University students. Drivers offer empty seats, students request them, and safety and identity checks are built in.

- **Scheduled rides** with boarding codes, no-show handling and Green Points.
- **Live "Ride now" commute:** a driver goes online once, a passenger asks once, gets ranked offers, and the first accepted offer books the seat.
- **Verified accounts:** college email for passengers; student ID check against the university roster, with a human reviewer for anything that doesn't match.

## What I built

- The ride booking flow and the live "Ride now" commute matching, using **Socket.IO** for real-time updates.
- **Admin two-factor login**, purpose-bound one-time codes and a real password reset.
- A stricter ID rule: an ID is approved automatically only when the enrollment number on the card matches a roster record with the same name. Everything else goes to a reviewer.
- Automated backend tests for these features. The full backend suite passed 409 of 409 tests in December 2026.

A teammate built the original OCR that reads ID cards, along with much of the first version of the app.

## Tech stack

- **Frontend:** React, TanStack Start, Vite, Tailwind CSS; Android app with Capacitor
- **Backend:** Node.js, Express, TypeScript, Socket.IO
- **Database:** MongoDB
