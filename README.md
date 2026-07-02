# 🧠 Handwritten Digit Recognition using Artificial Neural Network (ANN)

## 📌 Project Overview

This project implements an **Artificial Neural Network (ANN)** to classify handwritten digits (0–9) using the **MNIST dataset**. The model is built using **TensorFlow/Keras** and demonstrates the complete Deep Learning workflow from data preprocessing to model evaluation.

---

## 🎯 Problem Statement

Given a grayscale image of a handwritten digit (28×28 pixels), predict which digit (0–9) it represents.

This is a **Multi-Class Classification** problem.

---

## 📂 Dataset

The project uses the **MNIST Handwritten Digit Dataset**, which is available directly in TensorFlow.

Dataset Details:

- **Training Images:** 60,000
- **Testing Images:** 10,000
- **Image Size:** 28 × 28 pixels
- **Classes:** 10 (Digits 0–9)

---

## 🛠 Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📊 Project Workflow

### 1. Load Dataset

- Import MNIST dataset
- Understand dataset structure

### 2. Data Exploration

- Display sample handwritten digits
- Check image dimensions
- Understand pixel values

### 3. Data Preprocessing

- Normalize pixel values (0–255 → 0–1)
- Flatten 28×28 images into 784-dimensional vectors

### 4. Build ANN Model

- Input Layer (784 Features)
- Hidden Layer (128 Neurons, ReLU)
- Hidden Layer (64 Neurons, ReLU)
- Output Layer (10 Neurons, Softmax)

### 5. Compile Model

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Metric: Accuracy

### 6. Train Model

- Train the ANN using the training dataset
- Validate using a validation split

### 7. Evaluate Model

- Evaluate performance on the test dataset
- Predict handwritten digits
- Compare predicted and actual labels

---

## 🧠 ANN Architecture

```
Input Layer (784 Features)
            │
            ▼
Dense Layer (128 Neurons)
Activation: ReLU
            │
            ▼
Dense Layer (64 Neurons)
Activation: ReLU
            │
            ▼
Output Layer (10 Neurons)
Activation: Softmax
```

---

## ⚙ Model Configuration

| Parameter | Value |
|-----------|-------|
| Optimizer | Adam |
| Loss Function | Sparse Categorical Crossentropy |
| Activation (Hidden) | ReLU |
| Activation (Output) | Softmax |
| Epochs | 10 |
| Batch Size | 32 |

---

## 📈 Model Performance

- Test Accuracy: **~97–98%**
- High accuracy on handwritten digit recognition
- Successfully classifies digits from 0 to 9

---

## 📚 Concepts Covered

- Artificial Neural Networks (ANN)
- Dense Layers
- Forward Propagation
- Backpropagation
- ReLU Activation Function
- Softmax Activation Function
- Sparse Categorical Crossentropy
- Adam Optimizer
- Multi-Class Classification
- Image Normalization
- Flatten Layer
- Model Evaluation
- Prediction using `argmax()`

---

## 📂 Project Structure

```
ANN-MNIST-Digit-Classification/
│
├── notebooks/
│   └── ANN_MNIST.ipynb
│
├── images/
│   ├── sample_image.png
    ├── sample_image2.png
│   └── model_loss.png
│
├── README.md
│
├── requirements.txt
│
└── .gitignore
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/RutikKanzariya/ANN-MNIST-Digit-Classification.git
```

### 2. Move into the project folder

```bash
cd ANN-MNIST-Digit-Classification
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open

```
ANN_MNIST.ipynb
```

Run all cells to train and evaluate the model.

---

## 🚀 Future Improvements

- Hyperparameter Tuning
- Dropout Regularization
- Batch Normalization
- Early Stopping
- Learning Rate Scheduling
- Convolutional Neural Networks (CNN)
- Model Deployment with Streamlit or Flask

---

## 👨‍💻 Author

**Rutik Kanzariya**

Learning Deep Learning through practical implementation of ANN, CNN, and modern neural network architectures.

---

## ⭐ If you found this project helpful, consider giving it a star!