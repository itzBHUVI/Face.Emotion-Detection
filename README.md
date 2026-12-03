# Face Emotion Detection Using CNN & Deep Learning

<p align="center">
  <b>A Real-Time Facial Emotion Recognition System Using Python, CNN, TensorFlow and OpenCV</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange?logo=tensorflow" />
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv" />
  <img src="https://img.shields.io/badge/Status-Under%20Development-yellow" />
</p>

## Overview

Face Emotion Detection is a computer vision and deep learning project designed to recognize human facial expressions in real time.

The system uses a Convolutional Neural Network (CNN) to classify facial expressions into seven emotion categories. OpenCV Haar Cascade is used to detect faces from live webcam input, and the trained CNN model predicts the corresponding emotion.

## Features

- Real-time face detection using OpenCV.
- CNN-based facial emotion classification.
- Seven emotion categories.
- Live webcam integration.
- Image preprocessing and normalization.
- Data augmentation for training.
- Class weighting to address dataset imbalance.

## Emotion Categories

| No. | Emotion |
|---|---|
| 1 | Angry |
| 2 | Disgust |
| 3 | Fear |
| 4 | Happy |
| 5 | Sad |
| 6 | Surprise |
| 7 | Neutral |

## Technologies & Tools

| Technology | Application |
|---|---|
| Python | Core programming |
| TensorFlow | Deep learning |
| Keras | CNN architecture |
| OpenCV | Face detection |
| NumPy | Data processing |
| Scikit-learn | Class weighting and data splitting |
| FER2013 | Training dataset |
| VS Code | Development environment |

## Dataset

**FER2013 – Facial Expression Recognition 2013**

The project uses the FER2013 dataset containing 35,887 facial expression images across seven emotion categories.

**Dataset preparation:**
- Image dimensions: 96 × 96 × 3
- Training samples before validation split: 28,709
- Validation samples: 4,307
- Testing samples: 7,178
- Normalization: 0–1
- Label encoding: One-hot encoding

The prepared `.npy` dataset files are not included in this repository.

## Model Architecture

The project implements a custom Convolutional Neural Network.

**Architecture components:**

1. Input layer – 96 × 96 × 3
2. Convolutional layers – 32, 64 and 128 filters
3. Batch Normalization
4. Max Pooling
5. Dropout Regularization
6. Flatten Layer
7. Dense layers – 512 and 256 neurons
8. Softmax output – 7 emotion classes

**Training configuration:**
- Optimizer: Adam
- Learning rate: 0.0001
- Loss function: Categorical Crossentropy
- Batch size: 32
- Maximum epochs: 30
- Early Stopping
- Model Checkpointing
- Reduce Learning Rate on Plateau
- Class Weight Balancing

## Project Workflow

```text
FER2013 Dataset
       |
       v
Data Preprocessing
       |
       v
Image Normalization
       |
       v
Data Augmentation
       |
       v
CNN Model Development
       |
       v
Model Training
       |
       v
Model Evaluation
       |
       v
OpenCV Face Detection
       |
       v
Webcam Input
       |
       v
Emotion Prediction
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Face-Emotion-Detection.git
```

### 2. Navigate to the Project

```bash
cd Face-Emotion-Detection
```

### 3. Create a Virtual Environment

```bash
python -m venv fresh_env
```

### 4. Activate Environment (Windows)

```bash
fresh_env\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Prepare Dataset

Place the following files inside the `dataset/` folder:

```text
dataset/
    X_train.npy
    X_test.npy
    y_train.npy
    y_test.npy
```

### 7. Train the Model

```bash
python src/train_model.py
```

### 8. Run Real-Time Detection

Ensure the trained model is available at the expected path:

```text
models/emotion_model.keras
```

Then run:

```bash
python src/webcam.py
```

Press `Q` to exit the webcam window.

## Results

The real-time face detection and webcam integration have been implemented.

The initial model training experiments revealed low validation accuracy and class imbalance challenges. Further optimization and independent test-set evaluation are required.

Final accuracy, precision, recall, F1-score and confusion matrix will be documented after model evaluation.

## Challenges

- Uneven distribution of emotion classes.
- Distinguishing visually similar expressions.
- Model input-shape compatibility.
- Real-time prediction consistency.
- Improving model generalization.

## Future Improvements

- Improve classification performance.
- Explore transfer learning with MobileNetV2.
- Improve emotion classification for minority classes.
- Develop a graphical user interface.
- Add prediction confidence scores.
- Implement confusion matrix and classification reports.

## Author

**V BHUVANESHWARAN**

Engineering Student | Deep Learning | Computer Vision | Python

## License

This project is intended for educational and research purposes. Refer to the LICENSE file for usage and distribution terms.
