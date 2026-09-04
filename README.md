# Disease Prediction with Neural Networks

A Deep learning project that predicts disease outcomes using a neural network trained on the Indian Diabetes Dataset. It includes data preprocessing, TensorFlow/Keras neural network training, and evaluation with accuracy, precision, recall, F1-score, confusion matrix, and ROC-AUC.

## Overview

This project builds and trains a neural network to classify whether a patient has a disease or not based on various health metrics. The model achieves classification on the diabetes dataset with performance metrics including accuracy, precision, recall, and ROC-AUC.

## Features

- **Data Loading**: Fetches the Indian Diabetes Dataset from a public source
- **Preprocessing**: Normalizes features using MinMaxScaler and splits data into train/test sets
- **Neural Network**: 
  - Input layer with 16 units (ReLU activation)
  - Hidden layer with 8 units (ReLU activation)
  - Dropout layer (20%) for regularization
  - Output layer with sigmoid activation for binary classification
- **Evaluation**: Comprehensive metrics including confusion matrix, classification report, and ROC curve

## Requirements

- Python 3.7+
- scikit-learn
- pandas
- matplotlib
- seaborn
- tensorflow/keras

## Installation

```bash
pip install scikit-learn pandas matplotlib seaborn tensorflow
```

## Usage

Run the Jupyter notebook `Applied_AI.ipynb` to:
1. Install required libraries
2. Load the diabetes dataset
3. Preprocess and normalize the data
4. Train the neural network
5. Evaluate model performance with multiple metrics
6. Generate ROC curve visualization

## Results

The notebook generates:
- Training/validation accuracy plots
- Confusion matrix heatmap
- Classification report (precision, recall, F1-score)
- ROC curve with AUC score

## Dataset

The Indian Diabetes Dataset is sourced from https://raw.githubusercontent.com/plotly/datasets/master/diabetes.csv

##Author
Waqar Ahmad

## License

This project is open source and available under the MIT License.

