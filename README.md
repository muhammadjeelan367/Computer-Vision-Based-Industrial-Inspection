# 🔍 Computer Vision-Based Industrial Inspection System

> A real-time automated quality inspection system that uses **computer vision** techniques to detect, scan, and classify defects in manufactured bottles on a production line — served through an interactive **Flask web application**.

---

## 📋 Problem Statement

In manufacturing environments, manual visual inspection is **slow, inconsistent, and error-prone**. Human inspectors fatigue over long shifts, leading to missed defects and inconsistent quality standards.

This project automates the inspection process using computer vision to:
- **Detect bottles** on a moving production line using template matching
- **Scan bottle edges** using Canny edge detection for structural integrity
- **Identify defective products** by comparing against known good/bad templates
- **Count total production** throughput in real-time

---

## 🏗️ Solution Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    FLASK WEB APPLICATION                      │
│                                                              │
│  /                    → Home Dashboard                       │
│  /bottle_scanning     → Edge Detection Pipeline (Live)       │
│  /bottle_detection    → Template Matching Detection (Live)   │
│  /defect_detection    → Defect Analysis Interface            │
│  /batch_process_folder→ Batch Defect Analysis (API)          │
└──────────────────┬───────────────────────────────────────────┘
                   │
┌──────────────────▼───────────────────────────────────────────┐
│                 COMPUTER VISION PIPELINES                     │
│                                                              │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────┐  │
│  │  Bottle Edge     │  │  Bottle Detection │  │  Defect    │  │
│  │  Detection       │  │  Pipeline         │  │  Detection │  │
│  │  Pipeline        │  │  (Template Match) │  │  Pipeline  │  │
│  │  (Canny Edge)    │  │  + Object Track   │  │  (Match +  │  │
│  │                  │  │  + Counting       │  │  Compare)  │  │
│  └─────────────────┘  └──────────────────┘  └────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

---

## 🧰 Tech Stack

| Category | Technologies |
|---|---|
| **Language** | Python |
| **Computer Vision** | OpenCV (cv2) — Template Matching, Canny Edge Detection, Gaussian Blur, Contour Analysis |
| **Web Framework** | Flask (with Jinja2 templates) |
| **Visualization** | Matplotlib |
| **Video Processing** | Real-time frame-by-frame processing with MJPEG streaming |

---

## 📂 Project Structure

```
Computer-Vision-Based-Industrial-Inspection/
├── app.py                                    # Flask web application (routes & streaming)
├── bottle_detection_pipeline.py              # Multi-scale template matching + object tracking
├── edge_detection_pipeline.py                # Canny edge detection on focus segments
├── defect_detection_pipeline.py              # Template-based defect classification
├── bottle_detector.py                        # Core CV utilities (blur, focus, draw)
├── automated_industrial_inspection_system.py # Standalone inspection script
├── data/                                     # Video files & template images
│   ├── bottle_production.mp4                 # Production line video feed
│   ├── template.jpeg                         # Reference "good" bottle template
│   └── defect_bottle_template.png            # Reference "defective" template
├── templates/                                # HTML templates for Flask UI
├── static/                                   # CSS/JS assets
├── output_directory/                         # Batch processing output
├── presentation/                             # Project presentation materials
└── requirements.txt
```

---

## ✨ Key Features

### 🎯 Bottle Detection Pipeline
- **Multi-scale template matching** across 20 scales (0.5x to 1.5x) for robust detection regardless of bottle size/distance
- **Object tracking** with distance-based track association to maintain identity across frames
- **Automatic counting** — tracks unique bottles and displays a running total

### 🔬 Edge Detection Pipeline
- **Canny edge detection** applied to a focused region of interest (ROI) on the production line
- **Focus segmentation** — highlights the inspection zone while optionally blurring the rest of the frame
- **Real-time streaming** — frames processed and served as MJPEG to the browser

### ⚠️ Defect Detection Pipeline
- **Dual-template comparison** — first matches against a "good" template; if no match, checks against a "defective" template
- **Visual annotations** — green boxes for ✅ good products, red boxes for ❌ defective products
- **Batch processing API** — process entire folders of images via `/batch_process_folder` endpoint with JSON results

### 🖥️ Web Interface
- **Live video streaming** directly in the browser (MJPEG over HTTP)
- **Interactive controls** — choose blur modes for edge detection scanning
- **RESTful API** for batch processing integration

---

## 🧠 My Learning Journey

This project deepened my understanding of applying **computer vision to real-world industrial problems**, bridging my mechanical engineering background with AI.

| Area | What I Learned |
|---|---|
| **Template Matching** | Implementing multi-scale template matching with OpenCV — understanding how `TM_CCOEFF_NORMED` works, threshold tuning, and handling scale variations. |
| **Object Tracking** | Building a simple but effective tracking system using Euclidean distance thresholds to associate detections across frames, without relying on deep learning trackers. |
| **Edge Detection** | Applying Canny edge detection with Gaussian blur preprocessing to isolate structural features of manufactured parts. |
| **Video Processing** | Processing video frame-by-frame in real-time, encoding JPEG frames, and streaming via MJPEG to a web browser — understanding the `multipart/x-mixed-replace` protocol. |
| **Web Integration** | Building a Flask application that serves CV outputs as live video streams, combining backend processing with frontend visualization. |
| **Industrial Domain** | Leveraging my manufacturing floor experience to design inspection zones, focus segments, and quality thresholds that mirror real production line workflows. |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Webcam or production line video file

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/Computer-Vision-Based-Industrial-Inspection.git
cd Computer-Vision-Based-Industrial-Inspection

# Create virtual environment
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

Then open `http://127.0.0.1:5000` in your browser to access the inspection dashboard.

### Run Standalone Inspection

```bash
python automated_industrial_inspection_system.py
```

---

## 📊 How It Works — Defect Detection Flow

```
Input Image
    │
    ▼
Convert to Grayscale
    │
    ▼
Multi-scale Template Matching (Good Template)
    │
    ├── Match Found (score ≥ 0.6)  ──► ✅ PASS (Green Box)
    │
    └── No Match ──► Try Defect Template
                         │
                         ▼
                    ❌ DEFECT (Red Box)
```

---

## 📄 License

This project is open-source. Feel free to use, modify, and distribute.
