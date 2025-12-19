# Air Canvas 🖌️✋

A **gesture-controlled virtual canvas** using **OpenCV** and **MediaPipe**.  
Draw in the air using your hand gestures captured by your webcam, select colors, and even erase — no mouse required!

---

## ✨ Features

- Real-time hand tracking with MediaPipe
- Gesture-based drawing: index finger to draw, index+middle to select color
- Color palette with multiple color options and eraser
- Virtual canvas overlayed on webcam feed
- Clear canvas with keyboard (`C`) and quit with (`Q`)
- Smooth drawing using previous and current hand positions

---

## 🛠️ Technologies Used

- Python 3.x
- OpenCV
- MediaPipe
- NumPy

---

## 🎮 Gesture Controls

| Gesture | Action |
|---------|--------|
| ☝️ Index finger only | Draw on canvas |
| ☝️☝️ Index + Middle fingers | Select color from top palette |
| ✋ Black color (eraser) | Erase drawing |

---

## 🎨 Color Palette

- **PURPLE**
- **BLUE**
- **GREEN**
- **YELLOW**
- **ERASER** (Black)

> Select by moving your hand into the top palette area with both index and middle fingers up.

---

## 🚀 How to Run

### 1️⃣ Install dependencies
```bash
pip install opencv-python mediapipe numpy
