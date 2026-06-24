# Stock Price Forecasting using LSTM Networks

A Deep Learning project that uses Long Short-Term Memory (LSTM) networks to forecast stock prices from historical market data.

## Overview

Stock market forecasting is a challenging time-series prediction problem that requires capturing temporal dependencies in sequential data.

This project implements both:

- Univariate LSTM Forecasting
- Multivariate LSTM Forecasting

using PyTorch to predict future stock prices based on historical observations.

---

## Objectives

- Forecast future stock prices using Deep Learning.
- Learn temporal patterns in financial time-series data.
- Compare univariate and multivariate forecasting approaches.
- Explore LSTM-based sequence modeling.

---

## Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn

---

## Project Variants

### Univariate Forecasting

Uses only:

```text
Previous Stock Price
```

to predict:

```text
Future Stock Price
```

---

### Multivariate Forecasting

Uses:

```text
Open
High
Low
Close
Volume
```

to predict:

```text
Future Stock Price
```

---

## Model Architecture

```text
Historical Stock Data
          ↓
Preprocessing
          ↓
Sequence Generation
          ↓
LSTM Layers
          ↓
Fully Connected Layer
          ↓
Price Prediction
```

### LSTM Configuration

| Parameter | Value |
|------------|---------|
| Hidden Units | 128 |
| LSTM Layers | 2 |
| Optimizer | Adam |
| Learning Rate | 0.0001 |
| Loss Function | MSE Loss |

---

## Workflow

```text
Raw Market Data
        ↓
Data Cleaning
        ↓
Feature Scaling
        ↓
Sequence Creation
        ↓
Train / Validation / Test Split
        ↓
LSTM Training
        ↓
Prediction
        ↓
Visualization
```

---

## Features

- Univariate Forecasting
- Multivariate Forecasting
- Train / Validation / Test Splits
- Sequence Modeling
- Data Normalization
- PyTorch Implementation
- Prediction Visualization

---

## Project Structure

```text
Stock-Price-Prediction-LSTM/

README.md
requirements.txt

Forecasting using LSTM(Univariate).ipynb
Forecasting using LSTM.ipynb
```

---

## Installation

```bash
git clone https://github.com/MokshGujar/Stock-Price-Prediction-LSTM.git

cd Stock-Price-Prediction-LSTM

pip install -r requirements.txt
```

---

## Running

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run:

```text
Forecasting using LSTM(Univariate).ipynb
```

for univariate forecasting.

Run:

```text
Forecasting using LSTM.ipynb
```

for multivariate forecasting.

---

## Applications

- Financial Forecasting
- Market Trend Analysis
- Investment Research
- Quantitative Finance
- Time-Series Analysis

---

## Future Improvements

- GRU Networks
- Transformer-based Forecasting
- Attention Mechanisms
- Sentiment Analysis Integration
- Reinforcement Learning for Trading

---

## Author

### Moksh Gujar

B.Sc. Data Science  
M.Sc. Data Science (Pursuing)

Areas of Interest:

- Machine Learning
- Deep Learning
- Natural Language Processing
- Computer Vision
- Generative AI

Portfolio:

https://moksh-gujar-portfolio.netlify.app
