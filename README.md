# Power Plant Energy Prediction using Artificial Neural Network

## Project Overview

This project focuses on predicting electrical energy output of a combined cycle power plant using environmental parameters with a Deep Learning based regression model.

An Artificial Neural Network (ANN) was developed using PyTorch to learn the relationship between operational conditions and generated power output.

The model predicts power generation based on:

- Ambient Temperature
- Exhaust Vacuum
- Ambient Pressure
- Relative Humidity


## Dataset

Dataset contains 9568 samples collected from a combined cycle power plant.

### Features

| Feature | Description |
|---|---|
| AT | Ambient Temperature |
| V | Exhaust Vacuum |
| AP | Ambient Pressure |
| RH | Relative Humidity |

### Target

PE - Electrical Energy Output


## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- PyTorch
- Matplotlib


## Machine Learning Workflow

1. Data Loading
2. Exploratory Data Analysis
3. Missing Value Checking
4. Feature-Target Separation
5. Train-Test Split
6. Feature Scaling
7. ANN Model Development
8. Model Training
9. Loss Monitoring
10. Model Evaluation


## Deep Learning Architecture

Artificial Neural Network:

Input Layer:
- 4 neurons

Hidden Layer 1:
- 6 neurons
- ReLU activation

Hidden Layer 2:
- 6 neurons
- ReLU activation

Output Layer:
- 1 neuron


## Model Configuration

Optimizer:
- Adam

Loss Function:
- Mean Squared Error (MSE)

Training:
- Epochs: 100
- Batch Size: 32


## Evaluation Metrics

The model performance was evaluated using:

- Mean Squared Error (MSE)
- R² Score


## Results

The trained ANN successfully learned the relationship between environmental parameters and power generation output.

The model demonstrates the capability of deep learning methods for energy forecasting applications.


## Future Improvements

- Hyperparameter optimization
- Comparison with machine learning regression algorithms
- Deployment using Flask/FastAPI
- Real-time energy prediction system


## Author

Machine Learning Project - ANN Regression
