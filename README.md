# Handwritten Digit Recognition using PyTorch

A deep learning project where I built a Convolutional Neural Network (CNN) to recognize handwritten digits (0-9) using the MNIST dataset.

## What This Project Does

I trained a CNN model using PyTorch that can identify handwritten digits with high accuracy. This was my introduction to computer vision and understanding how neural networks process images.

## Dataset

I used the **MNIST Dataset** which contains:
- 60,000 training images of handwritten digits
- 10,000 test images
- Each image is 28×28 pixels in grayscale

## Model Architecture

I built a **Convolutional Neural Network** with:
- 2 convolutional layers for feature extraction
- 2 max pooling layers for reducing image size
- Dropout layer to prevent overfitting
- 2 fully connected layers for final classification
- Output layer with 10 neurons (one for each digit 0-9)

## Tech Stack

- Python 3.13
- PyTorch & torchvision
- matplotlib for visualization
- JupyterLab

## Results

After training the model for 10 epochs, I achieved approximately **98% accuracy** on the test dataset. The model successfully recognizes handwritten digits with high precision.

## Key Learnings

Through this project, I learned:
- How to load and preprocess image datasets in PyTorch
- Building CNN architectures from scratch
- Training neural networks using backpropagation
- Evaluating model performance on test data
- Visualizing model predictions