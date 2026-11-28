# ✋ Sign Language Alphabet Detection (Prototype)

A real-time **American Sign Language (ASL) alphabet** recognizer that runs on a webcam. It finds your hand, crops and normalizes it, and classifies it as one of the 26 letters (A–Z) using a trained Keras CNN.

> This is the early 2023 prototype. The fuller, later version is in **[Sign-Language-detection](https://github.com/Shazid08/Sign-Language-detection)**.

## ⚙️ How it works

1. **Capture:** reads frames from the webcam with OpenCV.
2. **Detect:** `cvzone`'s `HandDetector`, built on MediaPipe, finds one hand and its bounding box.
3. **Normalize:** crops the hand with padding, keeps the aspect ratio, and centers it on a 300×300 white canvas.
4. **Classify:** a Keras CNN (`Model/keras_model1.h5`) predicts the letter.
5. **Display:** draws the box and predicted letter on the live video.

## 📂 Contents

| Path | Description |
|---|---|
| `test.py` | Main script for real-time detection and classification |
| `Model/keras_model.h5`, `Model/keras_model1.h5` | Trained CNN models |
| `Model/labels.txt` | Class labels (A–Z) |
| `main.py` | PyCharm placeholder file (not used) |

## 🛠️ Tech stack

Python · OpenCV · MediaPipe (through cvzone) · TensorFlow / Keras · NumPy

## 🚀 Running it

```bash
git clone https://github.com/Shazid08/sign-language.git
cd sign-language
pip install opencv-python cvzone mediapipe tensorflow numpy
python test.py
```

Show one hand to the webcam. The predicted letter appears above it.
