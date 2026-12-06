# 🔥 Fire & Smoke Detection Using YOLO26

An object detection project that uses **YOLO26** to identify fire and smoke in images. The model is trained on a fire-and-smoke dataset from Roboflow and tested on validation images in a Jupyter/Google Colab notebook.

## ✨ Features

- Detects fire and smoke in images using object detection.
- Uses a lightweight **YOLO26n** model.
- Trains on a Roboflow dataset with configurable training settings.
- Runs predictions on individual images or randomly selected validation images.
- Visualizes detected objects with bounding boxes.

## 🛠️ Technologies

- Python
- Ultralytics YOLO26
- Roboflow
- PyTorch (via Ultralytics)
- OpenCV
- Matplotlib
- Pillow
- Jupyter Notebook / Google Colab

## 📁 Project Structure

```text
fire-smoke-detection/
├── fire_smoke_detection.ipynb  # Training and inference notebook
└── README.md                   # Project documentation
```

The dataset, training runs, and model weights are generated when the notebook is executed; they are not included in this repository by default.

## 📊 Dataset

The notebook downloads **Fire and Smoke Detection**, version 1, from the Roboflow workspace `ctu-k44ps`, project `fire-and-smoke-detection-thddv`, in YOLO26 format.

You will need your own Roboflow API key to download the dataset.

## 🚀 Getting Started

1. Clone this repository and open the notebook in Jupyter or Google Colab.
2. Install the dependencies:

   ```bash
   pip install roboflow ultralytics opencv-python matplotlib pillow
   ```

3. Download the dataset using your own Roboflow API key:

   ```python
   from roboflow import Roboflow

   rf = Roboflow(api_key="YOUR_ROBOFLOW_API_KEY")
   project = rf.workspace("ctu-k44ps").project("fire-and-smoke-detection-thddv")
   version = project.version(1)
   dataset = version.download("yolo26")
   ```

   **Security:** Never commit a real API key to GitHub. For a shared notebook, use a secret manager or an environment variable instead.

4. Train the YOLO26n model:

   ```python
   from ultralytics import YOLO

   model = YOLO("yolo26n.pt")
   model.train(
       data=f"{dataset.location}/data.yaml",
       epochs=30,
       imgsz=640,
       patience=10,
       lr0=0.001,
       optimizer="SGD",
   )
   ```

5. Run inference using the trained model:

   ```python
   from ultralytics import YOLO

   model = YOLO("runs/detect/train/weights/best.pt")
   results = model("path/to/image.jpg", conf=0.5, save=True)
   results[0].show()
   ```

   Replace `path/to/image.jpg` with a real image path. If Ultralytics saves the training run under a different folder (such as `train2`), update the weights path accordingly.

## ⚙️ Training Configuration

| Parameter | Value |
|---|---|
| Model | YOLO26n (`yolo26n.pt`) |
| Task | Object detection |
| Epochs | 30 |
| Image size | 640 × 640 |
| Optimizer | SGD |
| Initial learning rate | 0.001 |
| Early-stopping patience | 10 |

## 🖼️ Testing & Visualization

The notebook includes two inference examples:

- Prediction on a specified validation image with a confidence threshold of `0.8`.
- Prediction on a randomly selected validation image with a confidence threshold of `0.5`, displayed using OpenCV and Matplotlib.

For the random-image visualization cell, make sure these imports are available:

```python
import os
import cv2
import matplotlib.pyplot as plt
```

The image paths in the original notebook are specific to its Google Colab environment. Update them if you run the project elsewhere.

## 🎯 Potential Applications

- Early visual warning systems for fire and smoke.
- Monitoring camera footage in safety-focused projects.
- Research and experimentation with real-time object detection.

> **Note:** This is an experimental computer vision project, not a certified fire alarm or emergency detection system. It should not replace approved safety equipment or human monitoring.

## 🔮 Future Improvements

- Add real-time webcam/video detection.
- Build a Streamlit dashboard for image uploads and predictions.
- Evaluate performance with precision, recall, and mAP metrics.
- Add configurable alerts and logging for detected events.

## 📌 Project Status

Notebook-based model training and image inference are implemented. Live monitoring, dashboards, and automated alerts are possible future extensions.
