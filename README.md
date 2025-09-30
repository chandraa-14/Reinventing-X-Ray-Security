# YOLO-Based X-Ray Security
**Deep Learning & Computer Vision for Enhanced Baggage Screening**

## Overview
In response to the critical need for improved security screening, this project introduces an innovative approach using automated deep learning and computer vision techniques. It leverages YOLO-based object detection to analyze X-ray images of baggage, identifying potential threats efficiently and accurately. The project provides a user-friendly interface for real-time visualization of detected threats, supporting informed decision-making by security personnel.

---

## Features
- YOLO-based detection of hazardous or suspicious items in X-ray images
- Preprocessing and visualization of baggage scans
- Evaluation using mean Average Precision (mAP)
- Designed for ease of use and integration in security workflows

---

## Notebook
All functionality is implemented in the Jupyter Notebook:

`SIXray_YOLOv589.ipynb`

---

## Installation
1. Clone the repository:
```bash
git clone https://github.com/NEW_USERNAME/Reinventing-X-Ray-Security.git
cd Reinventing-X-Ray-Security

```
2. Install dependencies (Python 3.x recommended):
```bash
pip install -r requirements.txt
```
Note: GPU support is recommended for faster YOLO inference.

## Usage
1. Open the Jupyter Notebook:
```
jupyter notebook SIXray_YOLOv589.ipynb
```

2. Follow the notebook cells to:
-> Load sample X-ray images
-> Preprocess the images
-> Run YOLO detection
-> Visualize detected threats in real-time

## Tech Stack

- Python 3.x
- Jupyter Notebook
- YOLO (v5 / v8 / v9)
- OpenCV, NumPy, Matplotlib

## Evaluation
-Mean Average Precision (mAP) for detection accuracy

Confusion matrices for different YOLO models

Speed and usability analysis included in the notebook
