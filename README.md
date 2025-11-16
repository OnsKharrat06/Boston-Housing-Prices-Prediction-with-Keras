# Boston Housing Prices Prediction with Keras

A machine learning project that predicts Boston housing prices using a deep neural network built with Keras and TensorFlow.

## Overview

This project implements a regression model to predict median house prices in Boston based on various features such as crime rate, property tax, number of rooms, and other housing-related attributes. The model uses a feedforward neural network architecture with multiple dense layers.

## Author

Ons Kharrat

## Features

- Data preprocessing and normalization
- Deep neural network architecture with Keras
- Model training with validation
- Performance visualization (loss and MAE metrics)
- Regression-based price prediction

## Requirements

The project requires the following Python libraries:

- numpy
- matplotlib
- tensorflow
- keras

## Installation

1. Clone or download this repository
2. Install the required dependencies:

```bash
pip install numpy matplotlib tensorflow keras
```

## Usage

1. Open the Jupyter notebook `boston-housing-prices-prediction-with-keras.ipynb`
2. Run all cells sequentially to:
   - Load and preprocess the Boston Housing dataset
   - Build the neural network model
   - Train the model
   - Visualize training performance

## Model Architecture

The neural network consists of:

- Input layer: 13 features (housing attributes)
- Hidden layer 1: 128 neurons with ReLU activation
- Hidden layer 2: 64 neurons with ReLU activation
- Output layer: 1 neuron (for regression prediction)

The model uses:

- Optimizer: Adam (learning rate = 0.01)
- Loss function: Mean Squared Error (MSE)
- Metrics: Mean Absolute Error (MAE)
- Training: 100 epochs with batch size of 32

## Dataset

The project uses the Boston Housing dataset, which is automatically downloaded from TensorFlow/Keras datasets. The dataset contains:

- 13 input features (e.g., crime rate, average number of rooms, property tax rate)
- Target variable: Median house prices in thousands of dollars

## Results

The model is trained for 100 epochs and tracks both training and validation performance. The notebook includes visualizations showing:

- Mean Absolute Error (MAE) over epochs
- Loss (MSE) over epochs

