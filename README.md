# 🧠 Custom Object Detection Toolkit (Dataset Collector + Haar Cascade Detector)

This project provides **two essential tools** for building a custom object detection pipeline:

1. **Image Dataset Collector** — captures & saves high-quality training images from a webcam
2. **Haar Cascade Object Detector** — performs real-time object detection using `.xml` Haar cascade models

Both scripts work together to allow you to **collect images, train your own HaarCascade, and test detection live**.

---

## 📌 Features

### **1. Dataset Collector**

✔ Automatically captures images from the webcam
✔ Filters out blurry images using Laplacian variance
✔ Saves images into unique folders
✔ Adjustable resolution, brightness, and grayscale options
✔ Ideal for collecting training data for ML / Haar cascades / YOLO

### **2. Haar Cascade Object Detector**

✔ Loads any HaarCascade XML (face, eyes, license plates, custom models, etc.)
✔ Real-time detection through webcam
✔ Adjustable parameters via trackbars:

* Scale factor
* Neighbors
* Minimum area
* Brightness

✔ Draws bounding boxes and labels on detected objects

---

# 📂 Project Structure

```
📦 custom-object-detection
 ┣ 📂 data
 │   ┗ 📂 images         # Saved training dataset (auto-generated)
 ┣ 📂 haarcascades       # HaarCascade XML files
 │   ┣ haarcascade_frontalface_default.xml
 │   ┣ haarcascade_eye.xml
 │   ┣ haarcascade_license_plate.xml
 │   ┗ (your custom cascades)
 ┣ 📜 dataset_collector.py
 ┣ 📜 haar_detector.py
 ┗ 📜 README.md
```

---

# 📸 Part 1 — Dataset Collector

This script captures images from your webcam and **automatically saves only sharp, usable frames** to build a dataset for training custom detectors.

```python
import cv2
import os
import time
```

### 🔍 How it works

1. Opens webcam
2. Resizes frame
3. Computes **Laplacian variance** to estimate blur
4. Saves image only if:

   * Frame index matches module step
   * Blur score > minBlur (sharp enough)
5. Automatically creates unique dataset folder
6. Shows image preview if enabled

### 🧪 Adjustable Settings

| Variable                | Meaning                     |
| ----------------------- | --------------------------- |
| `moduleVal`             | Save 1 image every N frames |
| `minBlur`               | Minimum sharpness required  |
| `grayImage`             | Save grayscale or color     |
| `imgWidth`, `imgHeight` | Resize frames               |
| `showImage`             | Display the preview window  |
| `saveData`              | Enable/disable saving       |

### ▶️ Running

```bash
python dataset_collector.py
```

Press **Q** to quit.

---

# 🧿 Part 2 — Haar Cascade Object Detector

This script loads a HaarCascade XML file and runs real-time detection.

```python
path = 'haarcascades/haarcascade_frontalface_default.xml'
objectName = 'Arduino'
```

### 🔍 How it Works

1. Convert frame to grayscale
2. Apply Haar Cascade detection
3. Draw rectangles around detected objects
4. Display object name and bounding box

### 🧪 Real-Time Trackbars

| Trackbar       | Purpose                                     |
| -------------- | ------------------------------------------- |
| **Scale**      | Controls detection scale factor (1.1 → 1.5) |
| **Neig**       | Min neighbors (reduces false positives)     |
| **Min Area**   | Ignore small objects                        |
| **Brightness** | Adjust camera brightness                    |

### ▶️ Run

```bash
python haar_detector.py
```

Press **Q** to exit.

---

# 🗂️ Understanding HaarCascade XML Files

Haar Cascades are classical machine-learning models trained on **positive and negative image samples**.
The `.xml` files contain patterns learned during training.

Examples:

* `haarcascade_frontalface_default.xml` → detects faces
* `haarcascade_eye.xml` → detects eyes
* `haarcascade_smile.xml` → detects smiles
* `haarcascade_license_plate.xml` → detects license plates

You can also train your own using:

✔ OpenCV Haar training tools
✔ `opencv_traincascade`
✔ Custom positive/negative samples

If you want, I can generate a **full tutorial on how to train your own custom HaarCascade model**.

---

# 🔧 Requirements

Install dependencies:

```bash
pip install opencv-python numpy
```

If using PIL screen capture (optional):

```bash
pip install pillow
```

---

# 📝 Usage Summary

### **Dataset Collection**

```
python dataset_collector.py
```

→ Saves training images dynamically.

### **Object Detection**

```
python haar_detector.py
```

→ Runs Haar cascade detection.