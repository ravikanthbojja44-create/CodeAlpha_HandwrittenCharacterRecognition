# Handwritten Character Recognition using CNN

## Project Overview

This project implements a Handwritten Character Recognition system using a Convolutional Neural Network (CNN) and the MNIST dataset. The model is trained to recognize handwritten digits from 0 to 9.

## Objective

The objective of this project is to build a deep learning model capable of accurately identifying handwritten digits from image data.

## Dataset

The project uses the MNIST dataset, which contains:

* 60,000 training images
* 10,000 testing images
* Image size: 28 x 28 pixels
* Classes: Digits from 0 to 9

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* Jupyter Notebook

## Model Architecture

The CNN model consists of:

* Convolutional Layer (32 filters)
* Max Pooling Layer
* Convolutional Layer (64 filters)
* Max Pooling Layer
* Flatten Layer
* Dense Layer (128 neurons)
* Output Layer (10 neurons with Softmax activation)

## Steps Performed

1. Loaded the MNIST dataset.
2. Normalized pixel values.
3. Reshaped images for CNN input.
4. Built the CNN model.
5. Trained the model for 5 epochs.
6. Evaluated model performance on test data.
7. Predicted handwritten digits.

## Results

* Training Accuracy: 99.50%
* Validation Accuracy: 99.18%
* Validation Loss: 0.0265

The model achieved excellent performance in recognizing handwritten digits.

## Project Structure

```text
Handwritten-Character-Recognition/
│
├── notebooks/
│   └── Handwritten_Recognition.ipynb
│
├── models/
│
├── reports/
│
└── README.md
```

## Future Improvements

* Extend recognition to alphabets and characters.
* Develop a web application for real-time digit prediction.
* Support full word and sentence recognition.

## Author

Ravikanth Bojja

## Internship

CodeAlpha Machine Learning Internship Project
