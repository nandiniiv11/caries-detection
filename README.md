# caries-detection

# Dental Caries Detection using YOLOv8

## Overview

An AI-based dental caries detection system that uses computer vision and deep learning to identify dental caries (tooth decay) from dental images.

The project implements **YOLOv8 (You Only Look Once)**, an object detection model, to detect and localise potential caries regions in dental images using bounding-box predictions.

The objective is to explore how deep learning-based object detection can assist in the identification of dental caries across different dental image views.

## Objectives

- Develop a deep learning-based approach for dental caries detection.
- Detect and localise caries regions using bounding boxes.
- Preprocess and organise dental images and annotations into YOLO-compatible format.
- Prevent patient-level data leakage through patient-wise dataset splitting.
- Evaluate model performance using object detection and image-level classification metrics.

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning Framework | PyTorch |
| Object Detection | YOLOv8 (Ultralytics) |
| Image Processing | OpenCV |
| Numerical Computing | NumPy |
| Data Visualisation | Matplotlib |
| Development Environment | Kaggle Notebooks |
| Hardware Acceleration | NVIDIA GPU (CUDA) |

## Dataset

The project uses the Zenedo Caries Detection dataset, containing dental images and corresponding YOLO-format annotations.

**Dataset source:** [Kaggle – Zenedo Caries Detection](https://www.kaggle.com/datasets/nandiniiv9/zenedo-caries-detection)

The dataset includes multiple dental views:

- Frontal
- Left Lateral
- Right Lateral
- Maxillary Occlusal
- Mandibular

### Data Preprocessing

The preprocessing pipeline includes:

1. Extracting dental images and their corresponding YOLO annotations.
2. Retaining only the caries class (Class 0).
3. Excluding images containing other annotated classes.
4. Excluding annotations with out-of-range coordinates.
5. Handling images without annotation files as caries-free.
6. Organising images and labels into YOLO-compatible directory structures.

### Dataset Statistics

After preprocessing:

| Metric | Count |
|---|---:|
| Total Images | 5,925 |
| Positive Images | 1,824 |
| Negative Images | 4,101 |
| Unique Patients | 1,861 |
| Excluded (Other Classes) | 326 |
| Excluded (Invalid Coordinates) | 14 |

### Dataset Splitting

The dataset was divided into training, validation and testing sets using patient-wise splitting to prevent images from the same patient appearing across different subsets.

| Split | Images | Positive Images | Patients |
|---|---:|---:|---:|
| Training | 4,200 | 1,291 | 1,303 |
| Validation | 1,176 | 355 | 372 |
| Testing | 549 | 178 | 186 |

## Model Architecture and Training

The project uses the pretrained **YOLOv8s (Small)** model for single-class object detection.

### Training Configuration

| Parameter | Value |
|---|---|
| Model | YOLOv8s |
| Pretrained Weights | yolov8s.pt |
| Epochs | 50 |
| Image Size | 640 × 640 |
| Batch Size | 16 |
| Optimizer | AdamW |
| Initial Learning Rate | 0.001 |
| Weight Decay | 0.0005 |
| Early Stopping Patience | 10 |
| Random Seed | 42 |
| Hardware | NVIDIA Tesla T4 GPU |

## Results and Evaluation

The trained model was evaluated on both validation and independent test subsets.

### Object Detection Performance

| Metric | Validation | Test |
|---|---:|---:|
| Precision | 0.846 | 0.849 |
| Recall | 0.866 | 0.853 |
| mAP@50 | 0.925 | 0.921 |
| mAP@50:95 | 0.738 | 0.724 |

### Image-Level Evaluation

An additional evaluation was performed to determine whether an image contained at least one ground-truth caries annotation and whether the model predicted at least one detection.

At a confidence threshold of 0.25:

| Metric | Result |
|---|---:|
| True Positives | 165 |
| False Positives | 29 |
| False Negatives | 13 |
| True Negatives | 342 |
| Sensitivity | 92.70% |
| Specificity | 92.18% |

### Per-View Evaluation

The model was additionally evaluated across different dental image views.

| Dental View | Test Images | Ground-Truth Boxes | mAP@50 |
|---|---:|---:|---:|
| Frontal | 100 | 2 | 0.011 |
| Left Lateral | 96 | 10 | 1.000 |
| Right Lateral | 99 | 8 | 0.615 |
| Maxillary Occlusal | 89 | 196 | 0.904 |
| Mandibular | 82 | 253 | 0.963 |

**Note:** The per-view results for Frontal, Left Lateral and Right Lateral views are based on very few annotated lesions and should not be interpreted as reliable estimates of performance.

## Project Workflow

The overall implementation follows these stages:

1. Dataset loading and exploration.
2. Image and annotation preprocessing.
3. Patient identification and data splitting.
4. YOLO-compatible dataset preparation.
5. Pretrained YOLOv8s model initialisation.
6. Model training and optimisation.
7. Validation and test evaluation.
8. Image-level sensitivity and specificity calculation.
9. Per-view performance analysis.
10. Visualisation of predicted bounding boxes and detection results.

## Repository Structure

```text
caries-detection-yolov8/
│
├── README.md
│
├── caries_detection_proj.ipynb
│
├── results/
│   ├── metrics.json
│   └── detection_visualisations/
│
└── models/
    └── caries_best_model.pt
```

*The results and model directories are suggested organisational structures. Include these files only if you export them from the Kaggle notebook.*

## How to Run

The project was developed and executed using Kaggle Notebooks with GPU acceleration.

1. Clone or download this repository.
2. Open the notebook in Kaggle or a compatible Jupyter environment.
3. Attach the Zenedo Caries Detection dataset.
4. Install the required dependencies:

```bash
pip install ultralytics numpy opencv-python matplotlib torch
```

5. Configure the dataset path according to your environment.
6. Execute the notebook cells sequentially to preprocess the dataset, train the model and evaluate its performance.

## Future Improvements

- Experiment with different YOLO architectures and model configurations.
- Improve detection performance across dental image views with limited annotations.
- Explore data augmentation and class imbalance handling.
- Investigate model generalisation on additional dental datasets.
- Develop a user-friendly interface for visualising detection results.

## Disclaimer

This project is developed for academic and research purposes. Its predictions are experimental and are not intended to replace professional dental examination, clinical diagnosis or medical advice.
