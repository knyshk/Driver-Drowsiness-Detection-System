# 🚗 Driver Drowsiness Detection System 😴

A real time deep learning system that detects driver fatigue using:

👁 Eye CNN for blink detection  
👄 Mouth CNN for yawning detection  
📍 Face Landmarks for accurate region extraction  
🚨 Smart alert system  

Runs smoothly on CPU and GPU.

---

## 🔍 Overview

This project uses computer vision and CNN models to monitor eye and mouth states from a live webcam feed.

Detection Logic:

• Eyes closed for more than 6 frames → ⚠ Warning  
• Yawning for more than 10 frames → 🚨 Drowsy Alert  
• Final decision based on combined predictions  

---

## ✨ Features

✔ Real time webcam detection  
✔ Eye open vs closed classification  
✔ Yawn vs no yawn classification  
✔ Confusion matrix and loss curve generation  
✔ Modular and clean structure  

---

## 📁 Project Structure

```
Driver-Drowsiness-Detection/
│
├── eye_cnn.py
├── mouth_cnn.py
├── train_eye_cnn.py
├── train_mouth_cnn.py
├── detector.py
├── utils.py
│
├── dataset/
│   ├── mouth/
│   │   ├── yawn/
│   │   └── no_yawn/
│   └── eyes/
│       ├── open/
│       └── closed/
│
├── models/
├── outputs/
│
└── README.md
```

---

## ⚙ Installation

### 1️⃣ Clone

```
git clone https://github.com/your-username/Driver-Drowsiness-Detection.git
cd Driver-Drowsiness-Detection
```

### 2️⃣ Install Dependencies

```
pip install opencv-python mediapipe tensorflow keras numpy matplotlib scikit-learn
```

---

## 📂 Dataset Format

```
dataset/
│── mouth/
│     ├── yawn/
│     └── no_yawn/
│── eyes/
      ├── open/
      └── closed/
```

Keep data clean and balanced for better accuracy.

---

## 🏋 Training

Train Mouth Model:

```
python train_mouth_cnn.py
```

Train Eye Model:

```
python train_eye_cnn.py
```

Outputs generated:

📊 outputs/confusion_matrix.png  
📉 outputs/loss_curve.png  

---

## 🎥 Run Detection

```
python detector.py
```

Webcam starts live monitoring.  
Press Q to exit.

---

## 🛠 Tech Stack

Python  
TensorFlow and Keras  
OpenCV  
Mediapipe  
Scikit Learn  
Matplotlib  

---

⭐ If you found this useful, consider starring the repository.