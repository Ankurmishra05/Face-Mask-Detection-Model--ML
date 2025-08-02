# 🛡️ Face Mask Detection System | Deep Learning + Real-Time Inference

A highly accurate, real-time face mask detection system built using deep learning and computer vision. It detects whether a person is wearing a **Mask**, **No Mask**, or wearing a **Mask Incorrectly**, using a fine-tuned MobileNetV2 model and OpenCV's deep neural face detection.

---

## 📌 Features

- 🔍 Real-time detection via webcam using OpenCV DNN face detector
- 🧠 Deep learning model trained on 12K+ images from [Kaggle Dataset](https://www.kaggle.com/datasets/ashishjangra27/face-mask-12k-images-dataset)
- ✅ Three classes: `Mask`, `No Mask`, and `Incorrect Mask`
- 🧪 High accuracy with transfer learning (MobileNetV2)
- 🚀 Supports model retraining and fine-tuning
- ⚙️ Robust inference with frame averaging and detection thresholding

---

## 📁 Project Structure
face-mask-detection/
│
├── dataset/ # Training dataset (downloaded manually or via kaggle API)
├── model_training.py # Model training and fine-tuning script
├── face_mask_detector_optimized.h5 # Trained MobileNetV2 model
├── face_mask_cam.py # Real-time webcam detection script

🎥 Real-Time Mask Detection (Webcam)
Once the model is trained and saved:Open in pycharm 
python face_mask_cam.py & also add face_mask_detector_optimized.h5 file in same project file
