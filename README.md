# Posture Detection

A real-time posture detection app that uses your webcam and MediaPipe pose estimation to detect bad sitting posture and alert you with audio cues.

Sit sideways to your camera — the app tracks your ear, shoulder, and hip to measure neck tilt and slouching angles.

## 📦 Libraries

- **OpenCV (`opencv-python`)** — Captures webcam frames, draws the skeleton overlay and posture status on screen, and handles the display window.
- **MediaPipe** — Google's ML framework for on-device pose estimation. Uses the Pose Landmarker model to detect 33 body keypoints (ear, shoulder, hip, etc.) from a 2D camera image — this is the core of the app.
- **NumPy** — Provides `arctan2` and `degrees` to calculate neck and torso angles from landmark coordinates.

The app also uses Python's standard library: `time` for alert timing and frame timestamps, `subprocess` to play sounds via macOS `afplay` without blocking the video loop, `os` for file path resolution, and `glob` to discover MP3 files in the sounds directory.

## 🛠 Prerequisites

- Python 3.14+
- macOS (audio alerts use `afplay`)
- A webcam
- [uv](https://docs.astral.sh/uv/) package manager

## 🚀 Setup

```bash
# Clone the repository
git clone https://github.com/berohlfs/posture-detection.git
cd posture-detection

# Download the pose landmarker model
curl -o app/pose_landmarker_lite.task -L https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/1/pose_landmarker_lite.task

# Install dependencies and run
cd app
uv run main.py
```

## 📖 Usage

1. Sit **sideways** to your camera so it can see your profile
2. The app shows a skeleton overlay and posture status in real time
3. If you slouch or tilt your head forward for more than 3 seconds, an audio alert plays
4. Press `q` or close the window to exit

## ⚙️ Configuration

These constants in `main.py` control the app's behavior:

| Constant | Default | Description |
|---|---|---|
| `NECK_ANGLE_THRESHOLD` | 15° | Max neck tilt before flagging bad posture |
| `TORSO_ANGLE_THRESHOLD` | 15° | Max slouch angle before flagging bad posture |
| `BAD_POSTURE_DELAY` | 3s | How long bad posture must be sustained before alerting |
| `ALERT_COOLDOWN` | 5s | Minimum time between consecutive alerts |

## 🔊 Custom Sounds

Drop `.mp3` files into `app/sounds/` — the app picks them up automatically and plays them in alphabetical order.
