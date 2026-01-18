# Hand Gesture Media Controller 🎥✋

A Python-based computer vision project that uses **hand gesture recognition** to control media keys (keyboard actions) in real time using your webcam.

This project leverages **OpenCV**, **MediaPipe**, and **PyAutoGUI** to detect hand landmarks, count fingers, and trigger keyboard events like play, pause, and navigation.

---

## 🚀 Features

- Real-time hand tracking using webcam
- Finger counting using MediaPipe hand landmarks
- Control media / keyboard actions with gestures
- Lightweight and fast gesture detection
- Works with presentations, media players, and browsers

---

## ✋ Gesture Controls

| Fingers Shown | Action Triggered |
|--------------|------------------|
| 1 Finger | Right Arrow |
| 2 Fingers | Left Arrow |
| 3 Fingers | Up Arrow |
| 4 Fingers | Down Arrow |
| 5 Fingers | Space Bar |

---

## 🛠️ Technologies Used

- **Python**
- **OpenCV**
- **MediaPipe**
- **PyAutoGUI**

---

## 📦 Installation

Install the required dependencies using pip:

```bash
pip install opencv-python mediapipe pyautogui
