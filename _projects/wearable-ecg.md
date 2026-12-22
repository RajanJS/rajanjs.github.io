---
layout: project
title: "Wearable ECG app"
description: "Letting clinics set how long a wearable ECG patch records, across a React Native app, a Django backend and a Bluetooth device."
image: "/assets/img/project/wearable-ecg/ecg-line.svg"
sort_order: 2
tags:
  - React Native
  - Django
  - Medical Device
---

_I changed the name of this project and left out the client. The pictures are illustrations, and the work described is real._

![Illustration in three steps: a clinic picks a recording length, a phone shows a recording with an ECG trace and a progress bar, then a notification says the recording is complete](/assets/img/project/wearable-ecg/how-it-works.webp)

*Illustration made for this page, with made-up data. It is not the real app.*

## Problem

The product is a wearable ECG patch. The patient wears it, a phone app receives the recording over Bluetooth, and the clinic gets the data.

Clinics needed to decide how long a patient's recording should run, and the recording had to finish by itself when that time was up. That sounds like a timer, but the state lives on both the phone and the server, and the phone can't promise exactly when it will run code in the background.

## Built

I joined an existing codebase for this feature, so I started by tracing how a recording moves through the mobile app, the backend and the tests. Then I kept the change small:

- **The clinic decides.** Clinic admins can set how long a recording runs. If they don't, a conservative default applies.
- **Automatic completion.** The app's background sync checks whether the time is up. If it is, the app ends the recording. A plain timer isn't enough, because the phone may pause the app.
- **Phone and server agree.** The app stores data on the phone first. When a recording completes, the app updates its local record and tells the server, using the API that already existed.
- **A clear message.** The patient gets a notification when the recording is complete, so they aren't left guessing.

![Illustration of four steps: the time runs out while the app is paused, the app syncs in the background, the recording ends on the phone and the server, and the patient gets a notification](/assets/img/project/wearable-ecg/background-check.webp)

## What health tech changed about the work

- **The patient stays in control.** Ending a recording by hand still works exactly as before.
- **Wording and behavior stay conservative.** In a medical product, a small change in what the app says or does can also affect the instructions that come with it.
- **A smaller change is a safer change.** I reused what was already built and tested, instead of adding new parts.

## Result

Recordings complete on their own at the length the clinic set, and ending or uploading one by hand still works.

I added tests on both sides. The backend tests cover the default and the values the app receives. The mobile tests cover the three cases that matter: time is up, already ended, and not yet.

## Stack

- React Native, Expo and TypeScript
- SQLite on the phone
- Django and PostgreSQL, with a REST API
- Bluetooth Low Energy
- Jest and pytest

## Evidence

I left the product name out, so there is no public link for this one. I'm happy to talk through my part of the work and its trade-offs.
