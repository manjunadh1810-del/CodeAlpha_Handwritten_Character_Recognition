# ✍️ Handwritten Character Recognition using CNN

## 📌 Project Overview

This project was developed as part of the CodeAlpha Machine Learning Internship.

The objective of this project is to recognize handwritten digits using Deep Learning techniques. A Convolutional Neural Network (CNN) was trained on the MNIST dataset to accurately classify handwritten digits from 0 to 9.

Handwritten Character Recognition is widely used in applications such as postal code recognition, bank cheque processing, document digitization, and optical character recognition systems.

---

## 🎯 Objectives

* Recognize handwritten digits from images
* Learn image preprocessing techniques
* Implement Convolutional Neural Networks (CNN)
* Train and evaluate a Deep Learning model
* Predict handwritten digits with high accuracy

---

## 📊 Dataset Information

Dataset: MNIST Handwritten Digits Dataset

Dataset Statistics:

* Training Images: 60,000
* Testing Images: 10,000
* Image Size: 28 × 28 pixels
* Number of Classes: 10 (Digits 0–9)

---

## 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* Jupyter Notebook

---

## 🔍 Data Preprocessing

The following preprocessing steps were performed:

* Loaded the MNIST dataset
* Visualized handwritten digit images
* Normalized pixel values from 0–255 to 0–1
* Reshaped images for CNN input
* Converted labels using One-Hot Encoding

---

## 🧠 Deep Learning Model

A Convolutional Neural Network (CNN) was built using:

### CNN Architecture

1. Convolution Layer (Conv2D)
2. Max Pooling Layer
3. Flatten Layer
4. Dense Hidden Layer
5. Output Layer (Softmax)

---

## ⚙️ Model Configuration

* Optimizer: Adam
* Loss Function: Categorical Crossentropy
* Metric: Accuracy
* Epochs: 5

---

## 📈 Model Performance

### Test Accuracy

🎯 98%

The model successfully learned handwritten digit patterns and achieved excellent classification performance on unseen test data.

---

## 📊 Visualizations

* Sample Handwritten Digits
* Training Accuracy Graph
* Validation Accuracy Graph
* Training Loss Graph
* Validation Loss Graph

---

## 🔢 Prediction Example

Input Image:

Handwritten Digit

Output:

Predicted Digit: 7

The model can accurately identify handwritten digits from image inputs.

---

## 📂 Project Structure

CodeAlpha_Handwritten_Character_Recognition/

├── handwritten_recognition.ipynb

├── handwritten_digit_model.h5

├── README.md

├── requirements.txt

└── images/

---

## 🚀 Applications

* Optical Character Recognition (OCR)
* Bank Cheque Processing
* Postal Code Recognition
* Form Digitization
* Automated Data Entry Systems

---

## 🔮 Future Improvements

* Handwritten Alphabet Recognition
* Word Recognition Systems
* Real-Time Camera-Based Recognition
* EMNIST Character Dataset Integration
* Web Application Deployment using Streamlit

---

## 👨‍💻 Author

Manjunadh Prakash

Machine Learning Intern @ CodeAlpha

---

⭐ If you found this project useful, feel free to star the repository and connect with me on LinkedIn.
