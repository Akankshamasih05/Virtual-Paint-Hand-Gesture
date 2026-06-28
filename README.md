# Virtual Paint — Hand Gesture Drawing App

A real-time virtual painting application that lets you draw on screen using just your hand gestures, powered by **MediaPipe** for hand tracking and **OpenCV** for rendering.

## Demo

Control a full set of drawing tools — lines, rectangles, circles, freehand draw, and eraser — all without touching your keyboard or mouse. Just point your index finger at the camera!

## Features

- ✋ **Real-time Hand Tracking** — Uses MediaPipe to detect and track hand landmarks at 60fps
- ✏️ **Freehand Draw** — Draw freely by raising your index finger
- 📏 **Line Tool** — Draw straight lines between two points
- ⬜ **Rectangle Tool** — Drag to create rectangles
- ⭕ **Circle Tool** — Drag to draw circles of any size
- 🧹 **Eraser Tool** — Erase parts of your drawing with a circular eraser
- 🎨 **Tool Selector** — Hover your finger over the toolbar for 0.8s to switch tools

## How It Works

1. Your webcam feed is captured and flipped horizontally (mirror mode)
2. MediaPipe detects your hand and tracks 21 landmarks in real time
3. The **index fingertip (landmark 8)** controls the cursor position
4. **Raising the index finger** (detected via landmark 9 vs 12 vertical difference) activates drawing
5. Hovering over the **top toolbar** for 0.8 seconds selects a tool
6. Drawings are rendered on a white mask and blended onto the live camera feed

## Gesture Controls

| Gesture | Action |
|---|---|
| Index finger raised, hovering toolbar | Select tool |
| Index finger raised, drawing area | Draw / interact |
| Index finger lowered | Commit shape (line, rect, circle) |
| Index finger raised on Erase tool | Erase |

## Tools

| Tool | Description |
|---|---|
| `line` | Draw a straight line |
| `rectangle` | Draw a rectangle |
| `draw` | Freehand drawing |
| `circle` | Draw a circle |
| `erase` | Erase drawn content |

## Requirements

- Python 3.7+
- Webcam

## Installation

```bash
# Clone the repository
git clone https://github.com/Akankshamasih05/Virtual-Paint-Hand-Gesture.git
cd Virtual-Paint-Hand-Gesture

# Install dependencies
pip install -r requirements.txt
```

## Usage

```bash
python virtual_paint_app.py
```

- A window titled **"paint app"** will open showing your webcam feed
- Point your finger at the **toolbar** at the top to select a tool
- Start drawing in the canvas area
- Press **ESC** to quit

## Tech Stack

| Library | Purpose |
|---|---|
| `mediapipe` | Real-time hand landmark detection |
| `opencv-python` | Video capture, rendering, drawing |
| `numpy` | Mask and array operations |

## Project Structure

```
virtual-paint/
├── virtual_paint_app.py   # Main application
├── tools.png              # Toolbar image overlay
├── requirements.txt       # Python dependencies
└── README.md
```

## Author

**Akankshamasih05**
