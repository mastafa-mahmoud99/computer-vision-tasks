# CIFAR-10 Image Classification: CNN vs Pretrained ViT

## Project Overview

This project focuses on image classification using the CIFAR-10 dataset.

It compares two deep learning approaches:

- **CNN:** A Convolutional Neural Network trained from scratch.
- **Vision Transformer (ViT):** A pretrained model fine-tuned on CIFAR-10.

The main goal is to evaluate the performance of both models and understand the differences between traditional CNN architectures and Vision Transformers.

## Dataset

CIFAR-10 contains:

- 60,000 color images.
- 10 different classes.
- Image dimensions: 32 × 32 × 3.
- 50,000 training images.
- 10,000 test images.

Classes: Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, and Truck.

## Models

### 1. CNN (Trained from Scratch)

A custom Convolutional Neural Network built and trained from scratch using TensorFlow and Keras.

### 2. Pretrained Vision Transformer (ViT)

A pretrained Vision Transformer loaded from Hugging Face and evaluated on CIFAR-10.

**Pretrained Model:** `aaraki/vit-base-patch16-224-in21k-finetuned-cifar10`

## Results

| Model | Test Accuracy | Test Loss |
|---|---:|---:|
| CNN (Trained from Scratch) | 66.80% | 0.9527 |
| Pretrained ViT | 97.88% | 0.2564 |

## Technologies Used

- Python
- TensorFlow / Keras
- PyTorch
- Hugging Face Transformers
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Kaggle Notebooks

## How to Run

1. Open the notebook using Kaggle.
2. Accept the CIFAR-10 competition rules.
3. Add CIFAR-10 as a notebook input.
4. Enable GPU acceleration.
5. Run the notebook cells.

## Project Goal

The main goal is to compare a CNN trained from scratch with a pretrained Vision Transformer and analyze their classification performance on the CIFAR-10 dataset.

## Author

Mostafa Mahmoud Kamal
