# Driver Distraction Alert 🚗💡

A real-time driver monitoring system that uses computer vision to detect **drowsiness and driver distraction** and provide immediate audio alerts to improve driving safety.

---

## 📌 Overview

**Driver Distraction Alert** continuously monitors a driver's face through a webcam and analyzes eye closure and head orientation in real time.

The system detects two major conditions:

- 😴 **Drowsiness** — Detects when the driver's eyes remain closed for more than **5 seconds**.
- 👀 **Side Distraction** — Detects when the driver looks to the left or right for more than **10 seconds**.

When a dangerous condition is detected, the system triggers an **audio buzzer alert** to bring the driver's attention back to the road.

> ⚠️ This project is a prototype intended for educational and research purposes and should not be used as a replacement for certified automotive safety systems.

---

## ✨ Features

- 🎥 **Real-Time Face Monitoring**
  - Uses a webcam for continuous driver monitoring.

- 😴 **Drowsiness Detection**
  - Detects prolonged eye closure.
  - Triggers an alert when eyes remain closed for more than 5 seconds.

- 👈 **Left Distraction Detection**
  - Detects prolonged head movement toward the left.
  - Alerts after more than 10 seconds.

- 👉 **Right Distraction Detection**
  - Detects prolonged head movement toward the right.
  - Alerts after more than 10 seconds.

- 🔊 **Audio Alerts**
  - Uses Pygame to play an audible warning.

- ⚡ **Real-Time Processing**
  - Continuously analyzes the driver's state through the webcam.

- 🪶 **Lightweight Architecture**
  - Built using Python and commonly available computer-vision libraries.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 🐍 Python | Core programming language |
| 👁️ OpenCV | Webcam and image processing |
| 🤖 MediaPipe | Face and facial landmark detection |
| 🔊 Pygame | Audio alert generation |

---

## ⚙️ How It Works

```text
             ┌──────────────────┐
             │   Webcam Input   │
             └────────┬─────────┘
                      ↓
             ┌──────────────────┐
             │ Face Detection   │
             │  & Landmarks     │
             └────────┬─────────┘
                      ↓
             ┌──────────────────┐
             │ Driver Analysis  │
             └───────┬───┬──────┘
                     │   │
              ┌──────┘   └──────┐
              ↓                 ↓
       ┌─────────────┐   ┌──────────────┐
       │ Eye Closure │   │ Head Position│
       │ Detection   │   │  Detection   │
       └──────┬──────┘   └──────┬───────┘
              │                 │
              ↓                 ↓
       > 5 seconds?      > 10 seconds?
              │                 │
              └────────┬────────┘
                       ↓
              ┌──────────────────┐
              │  Audio Buzzer 🔊 │
              └──────────────────┘
