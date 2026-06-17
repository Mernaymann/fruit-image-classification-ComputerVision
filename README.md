Fruit Image Classification
Overview

This project focuses on classifying fruit images into 10 different categories using Computer Vision and Machine Learning techniques. The objective is to build an object recognition system capable of identifying the fruit present in an image and predicting its corresponding class.

The project was developed as part of a Computer Vision mini-project and includes image preprocessing, model training, evaluation, and prediction on unseen images.

Dataset

The dataset used in this project is the Fruit Classification (10 Classes) dataset available on Kaggle.

Classes included in the dataset:

Apple
Orange
Avocado
Kiwi
Mango
Pineapple
Strawberries
Banana
Cherry
Watermelon

The dataset contains labeled fruit images collected and organized into ten categories for image classification tasks.

Dataset Source:
https://www.kaggle.com/datasets/karimabdulnabi/fruit-classification10-class

Project Workflow
1. Data Preprocessing
Image loading and resizing
Grayscale conversion (if applied)
Histogram Equalization (if applied)
Data normalization
Train-test split
2. Model Development

The classification model was trained using machine learning/deep learning techniques to recognize fruit categories from images.

3. Model Evaluation

Model performance was evaluated using:

Accuracy
Confusion Matrix
Classification Report
4. Prediction

The trained model can classify unseen fruit images and predict the corresponding fruit category.

Technologies Used
Python
Jupyter Notebook
NumPy
Pandas
OpenCV
Matplotlib
Scikit-learn
TensorFlow / Keras
Results

The model successfully learned discriminative visual features from fruit images and achieved strong classification performance on unseen test data.

Repository Structure

├── dataset/

├── notebooks/

├── models/

├── images/

├── Fruit_Classification.ipynb

├── report.pdf

└── README.md

Future Improvements
Increase dataset size
Apply data augmentation
Experiment with transfer learning models
Improve model generalization on real-world fruit images
