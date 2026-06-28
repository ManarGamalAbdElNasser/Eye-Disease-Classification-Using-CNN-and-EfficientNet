# Eye Disease Classification Using CNN and Transfer Learning

This repository contains a deep learning project for classifying eye diseases from retinal images using Convolutional Neural Networks (CNNs) and transfer learning techniques.

## Project Overview

The goal of this project is to classify eye diseases from medical images using deep learning approaches. Multiple convolutional neural network architectures were developed and compared, including custom CNN models and a pretrained EfficientNetB4 model.

---

## Dataset

The project uses an eye disease image classification dataset containing retinal images categorized into multiple disease classes.

---

## Data Preparation

The following preprocessing steps were applied:

* Loaded image paths and labels.
* Created a structured DataFrame.
* Split the dataset into training, validation, and testing sets.
* Applied image augmentation techniques.

---

## Model Development

The following models were implemented and compared:

* Custom CNN Model
* Improved CNN Model
* Transfer Learning Model using EfficientNetB4

---

## Model Evaluation

Model performance was evaluated using:

* Accuracy
* Classification Report
* Confusion Matrix
* Training and Validation Curves

---

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* Matplotlib
* Seaborn

---

## Conclusion

This project demonstrates the effectiveness of convolutional neural networks and transfer learning techniques for medical image classification tasks. The comparison between custom CNN architectures and EfficientNetB4 highlights the importance of pretrained models in improving image classification performance.
