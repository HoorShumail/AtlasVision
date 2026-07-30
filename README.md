# 🪖 AtlasVision

### YOLOv8-Powered Helmet Detection System

**AtlasVision** is a computer vision platform for detecting helmets in images and video using YOLOv8. It is built for safety compliance monitoring in construction sites, motorsports, and industrial environments, flagging missing protective equipment in real time.

Unlike manual safety audits, AtlasVision runs continuous, automated detection across live feeds, images, or recorded footage — with GPU acceleration for real-time performance.

It helps safety teams and site managers to:

* 🪖 Detect helmet compliance across images and video
* ⚡ Monitor live camera feeds in real time
* 📊 Export annotated results for audits and reporting
* 🎯 Tune detection sensitivity to their environment

---

# 🚀 Features

## 🔍 Detection

✅ Real-time helmet detection in images and video

✅ Live webcam feed support

✅ Customizable confidence thresholds

---

## 📊 Output & Reporting

✅ Bounding boxes with class labels (`helmet`, `no-helmet`)

✅ Exportable annotated results

✅ Batch processing over folders of media

---

## ⚡ Performance

✅ GPU acceleration via CUDA

✅ Lightweight inference with YOLOv8n/s/m variants

✅ Configurable input resolution

---

# 🏗️ System Architecture

```text
             Image / Video / Webcam Feed
                        │
                        ▼
              YOLOv8 Detection Model
                        │
                        ▼
          Confidence Threshold Filtering
                        │
                        ▼
          Bounding Box + Class Label Assignment
                        │
                        ▼
          Annotated Output (Image/Video/Live Overlay)
                        │
                        ▼
              Save / Display Results
```

---

# 🛠️ Tech Stack

## Model

* Ultralytics YOLOv8

## Backend

* Python
* PyTorch

## Vision & I/O

* OpenCV

## Acceleration

* NVIDIA CUDA (optional)

---

# 📂 Project Structure

```text
AtlasVision/
├── detect.py                # Inference script (image/video/webcam)
├── train.py                 # Custom training script
├── data.yaml                 # Class names & dataset paths
├── weights/
│   └── best.pt                # Trained YOLOv8 weights
├── assets/                   # Demo media
├── requirements.txt
└── README.md
```

---

# 🎯 How It Works

### 1️⃣ Provide Input

The user supplies an image, video, folder, or live webcam index.

↓

### 2️⃣ Run Detection

YOLOv8 processes each frame and identifies helmet/no-helmet regions.

↓

### 3️⃣ Apply Confidence Threshold

Detections below the configured confidence are filtered out.

↓

### 4️⃣ Annotate & Export

Bounding boxes and labels are drawn, and results are optionally saved to disk.

---

# 📊 Example Workflow

```text
Site Camera / Uploaded Media
      │
      ▼
Load YOLOv8 Weights
      │
      ▼
Run Inference (image/video/webcam)
      │
      ▼
Filter by Confidence Threshold
      │
      ▼
Draw Bounding Boxes + Labels
      │
      ▼
Save / Display Annotated Output
```

---

# 💡 Future Improvements

* Multi-class PPE detection (vests, gloves, goggles)
* Automated compliance alerts (email/SMS)
* Dashboard for historical compliance analytics
* Edge deployment (Jetson / Raspberry Pi)
* Integration with existing CCTV systems

---

# 🧑‍💻 Author

**Hoor Shumail**

AI Engineer | Machine Learning | Computer Vision

---

# 📜 License

This project is open source under the [MIT License](LICENSE).

> ⚠️ Note: this README follows standard YOLOv8 project conventions. Share `detect.py`/`train.py` or your actual CLI flags if you'd like these sections matched exactly to your code.
