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
```

### Detection Process

1. The webcam captures the driver's face.
2. OpenCV processes the video frames.
3. MediaPipe detects facial landmarks.
4. The system analyzes eye closure and head orientation.
5. Timers track how long the condition continues.
6. If a threshold is exceeded, an audio alert is triggered.
7. Monitoring continues until the driver's attention returns to a normal state.

---

## 🚨 Alert Conditions

| Condition | Threshold | Action |
|---|---|---|
| 😴 Eyes Closed | > 5 seconds | 🔊 Audio Alert |
| 👈 Looking Left | > 10 seconds | 🔊 Audio Alert |
| 👉 Looking Right | > 10 seconds | 🔊 Audio Alert |

---

## 📂 Project Structure

```text
DriverDistractionAlert/
│
├── main.py
├── requirements.txt
├── README.md
│
└── assets/
    └── buzzer.mp3
```

> The exact file structure may vary depending on the implementation.

---

## 💻 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/DriverDistractionAlert.git
```

### 2. Navigate to the Project

```bash
cd DriverDistractionAlert
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python main.py
```

Make sure your **webcam is connected and accessible** before starting the application.

---

## 📦 Requirements

The project requires the following Python libraries:

```text
opencv-python
mediapipe
pygame
```

You can install them using:

```bash
pip install opencv-python mediapipe pygame
```

Or install all dependencies from:

```bash
pip install -r requirements.txt
```

---

## 🖥️ Usage

After starting the application:

1. Allow access to your webcam.
2. Position your face clearly in front of the camera.
3. Continue monitoring normally.
4. The system analyzes your eye state and head direction.
5. If prolonged drowsiness or distraction is detected, the buzzer will sound.
6. Return your attention to the road to stop the warning condition.

---

## 📸 Screenshots

Add screenshots of the application here:

![Driver Monitoring](screenshots/monitoring.png)

You can include screenshots showing:

- Normal driver state
- Drowsiness detection
- Left distraction detection
- Right distraction detection
- Audio alert state

---

## 🎥 Demo

Add your project demonstration video here if available.

[▶️ Watch Project Demo](YOUR-DEMO-LINK)

---

## 🔮 Future Improvements

The project can be extended with:

- 🚨 Emergency SMS/call notification
- 📱 Mobile application integration
- 🗺️ GPS location tracking
- 📊 Driver behavior analytics
- 🧠 Advanced AI-based drowsiness detection
- 😐 Emotion/fatigue analysis
- 🚗 Vehicle integration
- ☁️ Cloud-based monitoring
- 🎙️ Voice warnings
- 📈 Driver safety reports
- 🌙 Improved performance in low-light conditions

---

## 🎯 Applications

This system can potentially be used as a prototype for:

- 🚗 Personal vehicles
- 🚌 Public transportation
- 🚛 Commercial trucks
- 🚕 Taxi and ride-sharing vehicles
- 🚚 Fleet management systems
- 🏭 Industrial vehicle monitoring

---

## ⚠️ Disclaimer

This project is developed **for educational and research purposes**.

It is a computer-vision prototype and may produce false positives or false negatives depending on lighting conditions, camera quality, driver position, and other environmental factors.

It should **not be considered a certified automotive safety system** or relied upon as the sole mechanism for preventing accidents.

---

## 👩‍💻 Author

**Parimala Jyothika Chopparapu**

B.Tech – Computer Science and Engineering

Interested in **Artificial Intelligence, Computer Vision, Full Stack Development, and Software Engineering**.

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ **Star** and sharing it with others interested in computer vision and AI-based safety systems.

---

> **Built with Python, OpenCV, MediaPipe & Pygame ❤️**
