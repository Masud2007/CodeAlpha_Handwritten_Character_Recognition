# CodeAlpha_Handwritten_Character_Recognition
Handwritten Digit Recognition using Convolutional Neural Networks (CNN), TensorFlow and Keras. This project uses the MNIST dataset to train a deep learning model that recognizes handwritten digits from 0 to 9. It achieved 98.94% accuracy on the test dataset.
# Handwritten Digit Recognition using CNN

## Project Overview
This project recognizes handwritten digits (0–9) using a Convolutional Neural Network (CNN). It uses the MNIST dataset and TensorFlow/Keras to build and train a deep learning model.

## Dataset
- Dataset: MNIST
- Training images: 60,000
- Testing images: 10,000
- Image size: 28 × 28 pixels
- Classes: Digits 0 to 9

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

## Model Architecture
- Convolutional Layer (32 filters)
- Max Pooling Layer
- Convolutional Layer (64 filters)
- Max Pooling Layer
- Flatten Layer
- Dense Layer (64 neurons)
- Output Layer (10 neurons with Softmax)

## Model Performance
- Training Accuracy: 99.28%
- Validation Accuracy: 98.95%
- Test Accuracy: 98.94%

## Project Files
- `CodeAlpha_Handwritten_Character_Recognition.ipynb` – Complete source code and implementation.
- `handwritten_digit_model.keras` – Trained CNN model.

## How to Run
1. Open the notebook using Google Colab.
2. Run the cells sequentially.
3. The MNIST dataset will be loaded automatically.
4. Train the model and evaluate its performance.
5. View handwritten digit predictions.

## Internship
Project completed as part of the CodeAlpha Machine Learning Internship.
