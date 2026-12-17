# OpenCV Virtual Air Keyboard (Hand Tracking)

A touchless virtual keyboard built with **Python**, **OpenCV**, **cvzone (MediaPipe Hand Tracking)**, and **pynput**. It renders a translucent on-screen QWERTY keyboard over a live mirrored webcam feed and lets you type into your system using hand gestures—no physical keyboard required.

## How It Works

- Captures a `1280x720` mirrored webcam stream (`cv2.VideoCapture(0)` + `cv2.flip(img, 1)`).
- Tracks up to 2 hands in real time using `cvzone.HandTrackingModule.HandDetector(detectionCon=0.8, maxHands=2)`.
- Draws a translucent maroon QWERTY layout (`Q–P`, `A–;`, `Z–/`) plus wide **`SPACE`** and **`BACKSPACE`** buttons.
- **Hover Feedback:** Moving your index fingertip (landmark `8`) over any key highlights it in green.
- **Gesture Click:** Raising **only your index finger** (`fingers == [0, 1, 0, 0, 0]`) while hovering triggers a keypress (highlights red, enforces a `0.50s` debounce per key, appends to the live on-screen text bar, and dispatches OS-level keystrokes via `pynput.keyboard.Controller`).

## Project Structure

```text
opencv_keybord/
├── VirtualKeyboard.py   # Full touchless virtual keyboard application
├── main.py              # Minimal hand-tracking starter script (landmarks & bounding box)
└── .gitignore
```

## Installation

### Prerequisites
- Python 3.8+
- A working webcam

### Setup

```bash
git clone https://github.com/wvwt9I0J/opencv_keybord.git
cd opencv_keybord
pip install opencv-python cvzone mediapipe numpy pynput
```

## Usage

Launch the full virtual keyboard:

```bash
python VirtualKeyboard.py
```

Or run the minimal hand-tracking prototype:

```bash
python main.py
```

### Controls
- **Aim:** Move your index fingertip over any key on the webcam overlay.
- **Press Key:** Hold only your index finger up (all other fingers folded) over the key.
- **Exit:** Press **`q`** while the OpenCV window is focused.
