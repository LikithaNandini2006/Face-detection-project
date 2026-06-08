# Face Detection & Gender Recognition using CNN and OpenCV

## Project Overview

This project is a Computer Vision application that uses OpenCV and a Convolutional Neural Network (CNN) to detect human faces and predict gender in real time.

The system can:

- Detect faces from webcam input
- Capture and save face images
- Train a CNN model using gender datasets
- Predict gender (Male/Female)
- Display prediction confidence percentage
- Recognize gender from a single image

---

## Features

✅ Real-time face detection using OpenCV

✅ Gender classification using CNN

✅ Confidence score display

✅ Face image capturing and storage

✅ Image-based gender recognition

✅ Webcam-based live prediction

---

## Project Structure

```text
FaceGenderDetection/
│
├── dataset/
│   ├── Male/
│   └── Female/
│
├── captured_faces/
│
├── models/
│   └── gender_model.h5
│
├── capture_faces.py
├── train_model.py
├── predict_gender.py
├── recognize_image.py
├── requirements.txt
└── README.md
```

---

## Technologies Used

- Python
- OpenCV
- TensorFlow
- Keras
- NumPy
- CNN (Convolutional Neural Network)

---

## Installation

### Clone Repository

```bash
git clone <your-repository-link>
cd FaceGenderDetection
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Dataset Preparation

Create the following folders:

```text
dataset/
│
├── Male/
└── Female/
```

Add gender images into the corresponding folders.

Example:

```text
dataset/
│
├── Male/
│   ├── male1.jpg
│   ├── male2.jpg
│
└── Female/
    ├── female1.jpg
    ├── female2.jpg
```

---

## Train the CNN Model

Run:

```bash
python train_model.py
```

After training completes:

```text
models/gender_model.h5
```

will be generated.

---

## Real-Time Gender Detection

Run:

```bash
python predict_gender.py
```

The webcam will open and display:

```text
Male 97.45%
```

or

```text
Female 95.12%
```

above the detected face.

---

## Recognize Gender from an Image

Run:

```bash
python recognize_image.py
```

Provide image path:

```text
test_images/person.jpg
```

The system will:

- Detect face
- Predict gender
- Display confidence score
- Show result on image

---

## CNN Architecture

The CNN model contains:

- Conv2D Layer (32 Filters)
- MaxPooling Layer
- Conv2D Layer (64 Filters)
- MaxPooling Layer
- Flatten Layer
- Dense Layer (128 Neurons)
- Output Layer (Sigmoid Activation)

---

## Requirements

```text
opencv-python
tensorflow
keras
numpy
pillow
matplotlib
scikit-learn
```

Install:

```bash
pip install -r requirements.txt
```

---

## Future Enhancements

- Multi-face gender detection
- Age prediction
- Face recognition with names
- Attendance management system
- GUI using Tkinter
- Deep learning models such as MobileNetV2

---
## Screenshots

### Gender Detection

![Gender Detection](screenshots/gender_detection.png)

### Model Training

![Training](screenshots/training.png)

### Image Recognition

![Recognition](screenshots/recognition.png)
## Author

Likitha Nandini

B.Tech Student | Data Science & Artificial Intelligence Enthusiast
# Face-detection-project
