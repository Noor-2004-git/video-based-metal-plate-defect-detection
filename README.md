# Video based Metal Plate Defect Detection Pipeline using YOLOv8

## Overview

This project implements an end-to-end industrial inspection pipeline for automated metal plate defect detection using YOLOv8.

The system processes a video stream, detects defects in metal plates, stores detection results in a database, and archives detected frames for future analysis.

The pipeline simulates a real-world manufacturing inspection system where products move through a conveyor line and are inspected automatically.

---

## Defect Classes

The model detects the following defect categories:

| Class ID | Defect Type |
| -------- | ----------- |
| 0        | Major Rust  |
| 1        | Scratches   |
| 2        | Total Rust  |

---

## Pipeline Architecture

```text
MP4 Video Stream
        │
        ▼
Frame Extraction
        │
        ▼
YOLOv8 Inference
        │
        ▼
Defect Detection
        │
        ├────────────► Save Annotated Frame
        │                     │
        │                     ▼
        │             Google Drive Storage
        │
        ▼
Store Detection Metadata
        │
        ▼
SQLite Database
```

---

## Features

* Video stream processing
* YOLOv8-based defect detection
* Detection every 3 seconds
* Automated frame archival
* SQLite database integration
* Timestamped inspection records
* Google Drive storage support
* Industrial inspection workflow simulation

---

## Technologies Used

* Python
* OpenCV
* Ultralytics YOLOv8
* SQLite
* Google Colab
* NumPy
* Pandas

---

## Project Structure

```text
project/

├── pipeline1.ipynb
├── README.md
├── inspection3.db   https://drive.google.com/file/d/1AoVfECMEFJvHwngJOkNwmdQIrSwrt2r7/view?usp=sharing
├── best_metal_plate.pt  https://drive.google.com/file/d/1CYfT7ZAfugP8v2bEi2QXo2ScCD2rztxg/view?usp=sharing
│
└── defect_frames3/    https://drive.google.com/drive/folders/1lMUnfFGz1SLZzJHLDAICLIW0xpv2uy2B?usp=sharing
      ├── frame_1.jpg
      ├── frame_2.jpg
      └── ...
```

---

## Database Schema

The pipeline stores detection results in SQLite.

Table: defects

| Column       | Description          |
| ------------ | -------------------- |
| id           | Unique Record ID     |
| timestamp    | Detection Timestamp  |
| frame_number | Video Frame Number   |
| defect_type  | Predicted Defect     |
| confidence   | Detection Confidence |
| image_path   | Saved Frame Path     |

---

## Model

Model Architecture:

YOLOv8n

Training Dataset:

MPDD Metal Plate Dataset

Detected Classes:

* Major Rust
* Scratches
* Total Rust

---

## Workflow

1. Upload video stream
2. Extract frames
3. Run YOLOv8 inference
4. Detect metal plate defects
5. Save annotated frames
6. Store detection metadata
7. Generate inspection records

---

## Sample Output

Detection Record:

```text
Frame: 180
Defect: scratches
Confidence: 0.95
Timestamp: 2026-06-09 18:35:22
```

Database Entry:

| Frame | Defect     | Confidence |
| ----- | ---------- | ---------- |
| 90    | major_rust | 0.97       |
| 180   | scratches  | 0.95       |
| 270   | total_rust | 0.99       |

---

## Applications

* Manufacturing Quality Inspection
* Surface Defect Detection
* Automated Visual Inspection
* Industrial AI Systems
* Conveyor Belt Monitoring
* Smart Factory Solutions

---

## Future Improvements

* Real-time webcam integration
* RTSP/IP camera support
* PostgreSQL integration
* Live monitoring dashboard
* Multi-camera deployment
* Defect analytics and reporting
* Cloud deployment

---

## Author

Noor Tandon

B.Tech Computer Engineering

Areas of Interest:

* Computer Vision
* Deep Learning
* Industrial AI
* Defect Detection
* Machine Learning
