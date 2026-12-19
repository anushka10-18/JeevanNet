<p align="center">
  <img src="docs/banner.svg" alt="JeevanNet Banner" width="100%" />
</p>

<h1 align="center">JeevanNet — Real-Time Facial Emotion Detection</h1>

<p align="center">
  A computer vision prototype using <strong>OpenCV</strong> and the <strong>FER (Facial Expression Recognition)</strong> library to detect human emotions from live camera / CCTV feeds in real time.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License" />
  <img src="https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white" alt="Python 3.9" />
  <img src="https://img.shields.io/badge/CV-OpenCV-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/FER-Emotion%20Detection-0d9488" alt="FER" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement & Solution](#problem-statement--solution)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [How It Works](#how-it-works)
- [Detection Workflow](#detection-workflow)
- [Installation & Setup](#installation--setup)
- [Running Locally](#running-locally)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

**JeevanNet** is an Ideathon computer vision prototype designed to analyze live camera/CCTV video streams and identify facial expressions frame by frame. The repository includes the runnable Python script (`main.py`), exploratory Jupyter notebooks (`Untitled.ipynb`, `Untitled1.ipynb`), a reproducible Conda environment file (`jeevannet_env.yml`), a demo video (`assets/demo_video.mp4`), and project presentation decks.

---

## Problem Statement & Solution

| Problem | Proposed Solution |
| --- | --- |
| Standard CCTV setups passively record video without surfacing immediate emotional or distress cues. | Apply real-time **Facial Expression Recognition (FER)** on camera frames via OpenCV to continuously classify dominant emotions and confidence scores. |

---

## Key Features

Verified from `main.py`, `Untitled1.ipynb`, and `jeevannet_env.yml`:

- **Live Camera Capture** — Opens the connected webcam / video source (`cv2.VideoCapture(0)`) for frame-by-frame processing.
- **Dominant Emotion & Confidence Scoring** — Calls `FER().top_emotion(frame)` to detect the top emotion label and score per frame.
- **Observed Emotion Outputs** — Sample execution logs in `Untitled1.ipynb` capture predictions including `happy`, `sad`, `angry`, `fear`, and `neutral` (and `None` when no face is detected).
- **Live Display Window** — Streams frames in an OpenCV preview window (`JeevanNet - Emotion Detector`) with `q` to quit cleanly.
- **Reproducible Environment** — Conda environment specification (`jeevannet_env.yml`) targeting Python 3.9.21.
- **Demo Video & Pitch Decks** — Includes `assets/demo_video.mp4`, `JeevanNet ppt(final).pdf`, `JeevanNet ppt(final).pptx`, and `BXE.pptx`.

---

## Technology Stack

Verified from `main.py` and `jeevannet_env.yml`:

- **Language:** Python 3.9.21
- **Computer Vision:** OpenCV (`cv2`)
- **Emotion Recognition:** `fer` (Facial Expression Recognition)
- **Additional Environment Packages:** `facenet-pytorch`, Jupyter / IPython (`ipykernel`, `notebook`)
- **Environment Management:** Conda (`jeevannet_env.yml`)

---

## How It Works

1. `main.py` initializes the `FER()` detector and opens video stream `0` via `cv2.VideoCapture(0)`.
2. Inside the capture loop, each frame is passed to `detector.top_emotion(frame)`.
3. Detected `(emotion, score)` tuples are printed to the console (e.g., `Emotion: happy, Score: 0.97`).
4. Each frame is displayed inside the `JeevanNet - Emotion Detector` window until the user presses **`q`**, releasing the camera cleanly.

---

## Detection Workflow

```mermaid
flowchart LR
    CAM[Webcam / CCTV Feed] --> CV[OpenCV VideoCapture]
    CV --> FER[FER().top_emotion]
    FER --> LOG[Console Log: Emotion & Score]
    CV --> WIN[OpenCV Live Preview Window]
    WIN -->|Press 'q'| EXIT[Release Camera & Close]
```

---

## Installation & Setup

### Option A — Using Conda (Recommended)

```bash
git clone https://github.com/anushka10-18/JeevanNet.git
cd JeevanNet
conda env create -f jeevannet_env.yml
conda activate JeevanNet
```

> **Note:** `jeevannet_env.yml` was exported on Windows (`pywin32`, `vc`, `msys2`). On macOS/Linux, use Option B instead.

### Option B — Using `pip`

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install opencv-python fer tensorflow
```

---

## Running Locally

```bash
python main.py
```

- Ensure a webcam is connected (or change `cv2.VideoCapture(0)` to a video file path such as `assets/demo_video.mp4` or an RTSP CCTV stream URL).
- Press **`q`** inside the preview window to stop and release the camera.

To explore the recorded sample run outputs:

```bash
jupyter notebook Untitled1.ipynb
```

---

## Project Structure

```text
JeevanNet/
├── LICENSE                      # MIT License
├── README.md                    # Project documentation
├── main.py                      # Real-time OpenCV + FER emotion detection script
├── Untitled.ipynb               # Exploratory notebook
├── Untitled1.ipynb              # Notebook with recorded emotion detection outputs
├── jeevannet_env.yml            # Conda environment export (Python 3.9.21)
├── jeevannet_env(1).yml         # Duplicate environment export
├── BXE.pptx                     # Supporting presentation deck
├── JeevanNet ppt(final).pdf     # Final pitch deck (PDF)
├── JeevanNet ppt(final).pptx    # Final pitch deck (PowerPoint)
├── assets/
│   └── demo_video.mp4           # Project demo video
└── docs/
    ├── banner.svg               # Repository banner
    └── JeevanNet ppt(final).pptx
```

---

## Future Improvements

- Overlay detected bounding boxes, emotion labels, and confidence scores directly onto the live video frame.
- Add multi-face tracking and configurable RTSP/CCTV stream inputs via CLI arguments.
- Add alert triggers/logging (e.g., sustained distress detection over a time window) with privacy safeguards and anonymized event counts.
- Replace duplicate files (`jeevannet_env(1).yml`, duplicate PPTX) and add a minimal cross-platform `requirements.txt`.

---

## Contributing

Contributions are welcome! Fork the repo, create a branch, commit your changes, and open a Pull Request.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
