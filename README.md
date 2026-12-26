# Automated and Smart Pneumonia Detection Application Using CNN

Graduation project submitted to the Department of Electrical Engineering, Faculty of Engineering, Ibb University, under the supervision of **Dr. Khaled Al-Sofi**.

## Overview
A Convolutional Neural Network (CNN) built **from scratch** (without transfer learning) to classify chest X-ray images into **Pneumonia** and **Normal**, paired with a **Flutter** mobile application using **TensorFlow Lite** for offline real-time inference.

## Dataset & Preprocessing
- **Source:** Kaggle chest X-ray dataset — **5,856 images** (4,273 Pneumonia, 1,583 Normal).
- **Split:** 4,274 Train | 877 Validation | 705 Test.
- **Balancing & Preprocessing:** Training set balanced via data augmentation (adding 1,964 Normal images to reach 3,119 per class), resized to `224x224`, normalized to `[0, 1]`.

## Key Reported Results
- **Parameters:** 3,043,778 (designed for lightweight mobile deployment compared to VGG-16, DenseNet121, ResNet101, and Xception).
- **Optimal Dropout Range:** 10%–15%.
- **Performance:** Accuracy up to **98.87%** (98.7% in summary tables), Precision **0.99**, Recall **0.99**, F1-score **0.99**.

## Contributors
- Yousef Naji Mohammed Saleh Ghaleb
- Amer Abdo Mohammed Ali
- Mohammed Ammar Nasser Damag
- Abdullah Mohammed Taha Ghaleb Al-Shawash
- Ayman Salah Ali Saleh Al-Joufi
- Esmail Saleh Mohammed Al Fahad

