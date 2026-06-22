# 👻 Ghost / Invisibility Mode

> A real-time computer vision project that makes you disappear using your webcam — powered by Python, OpenCV, and MediaPipe.

**Developer:** Prince Maurya

---

## 🚀 Demo

| Mode | Description |
|------|-------------|
| 👤 Normal | Live webcam feed with hand tracking active |
| 👻 Invisible | Person is replaced with the captured background in real time |

---

## 🧠 How It Works

1. **Background Capture** — During a 3-second calibration phase, the system captures and averages background frames to build a clean background model.
2. **Person Segmentation** — MediaPipe Selfie Segmentation isolates the person from the scene frame by frame.
3. **Invisibility Effect** — When triggered, the segmented person region is replaced with the stored background, making them disappear in real time.
4. **Gesture Control** — MediaPipe Hands tracks both hands:
   - Spread both hands apart → a yellow bounding box appears between your index fingers
   - Pinch thumb and index finger together → toggles invisibility ON/OFF

---

## ⚙️ Requirements

- Python 3.8 or higher
- A working webcam

### Install Dependencies

Dependencies are installed automatically on first run. To install manually:

```bash
pip install opencv-python numpy mediapipe
```

---

## ▶️ Usage

```bash
python main.py
```

To specify a camera index (e.g., external webcam):

```bash
python main.py 1
```

---

## ⌨️ Keyboard Controls

| Key | Action |
|-----|--------|
| `R` | Recalibrate background |
| `S` | Save screenshot |
| `Q` / `ESC` | Quit |

---

## 🤌 Gesture Reference

1. **Stand still for 3 seconds** → background is captured
2. **Show both hands spread apart** → yellow bounding box appears between index fingers
3. **Pinch thumb tip + index tip together** (either hand) → you vanish 👻
4. **Pinch again** → you reappear

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| OpenCV | Video capture & rendering |
| MediaPipe Selfie Segmentation | Person isolation |
| MediaPipe Hands | Gesture detection |
| NumPy | Frame processing & background modeling |

---

## 📁 Project Structure

```
Invisibility-Computer-Vision/
├── main.py         # Entry point — camera setup, calibration loop, key controls
├── engine.py       # Core logic — segmentation, hand tracking, HUD, portal rendering
├── README.md       # Project documentation
└── LICENSE         # MIT License
```

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).  
© 2026 Prince Maurya