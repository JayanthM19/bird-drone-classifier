# 🛰️ Aerial Object Classification (Bird vs Drone)

A deep learning project to classify aerial images as **Bird** or **Drone** using CNN and Transfer Learning (MobileNetV2).

---

## 🚀 Project Overview

This project builds a computer vision system that can:

- Classify aerial images into **Bird** or **Drone**
- Achieve high accuracy using **Transfer Learning**
- Provide predictions through a **Streamlit Web App**

---

## 🧠 Technologies Used

- Python
- TensorFlow / Keras
- MobileNetV2 (Transfer Learning)
- OpenCV / PIL
- Streamlit
- Matplotlib / Seaborn

---

## 📂 Dataset Structure
classification_dataset/
│
├── train/
│ ├── bird/
│ └── drone/
│
├── valid/
│ ├── bird/
│ └── drone/
│
└── test/
├── bird/
└── drone/


---

## 🔄 Project Workflow

1. Data Preprocessing
2. Data Augmentation
3. Custom CNN Model
4. Transfer Learning (MobileNetV2)
5. Model Training
6. Model Evaluation
7. Streamlit Deployment

---

## 📊 Model Comparison

| Model        | Accuracy |
|-------------|---------|
| Custom CNN  | 56%     |
| MobileNetV2 | 97–98%  |

---

## 📈 Results

- Achieved **~97–98% accuracy**
- Strong generalization on validation and test data
- Minor overfitting after epoch 5

---

## 🧪 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## 🖼️ Sample Outputs

### 🔹 Training Accuracy Graph
![Accuracy](images/accuracy.png)

### 🔹 Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

---

## 💻 Streamlit App

### Features:
- Upload image
- Predict Bird or Drone
- Display confidence score

Run locally:

```bash
streamlit run app.py

🎯 Applications

Airport Bird Strike Prevention
Drone Surveillance Systems
Wildlife Monitoring
Security & Defense


🙌 Author
Jayanth M