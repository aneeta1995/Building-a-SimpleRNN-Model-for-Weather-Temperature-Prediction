# Weather Temperature Prediction Using SimpleRNN

## 1. Project Overview

This project focuses on developing a Recurrent Neural Network (RNN) using the SimpleRNN architecture to predict the next day's temperature based on historical weather observations.

The project uses the Weather History dataset, which contains historical weather information such as temperature, humidity, wind speed and atmospheric pressure.

The objective is to understand time-series forecasting and apply deep learning techniques to predict future temperatures using previous weather patterns.

## 2. Dataset Description

**Dataset:** Weather History Dataset (`weatherHistory.csv`)

**Original dataset details:**
- Total records: 96,453
- Original time period: 2006–2016
- Original frequency: Hourly observations
- Original columns: 12

The dataset includes the following weather information:

- Formatted Date
- Temperature (C)
- Apparent Temperature (C)
- Humidity
- Wind Speed (km/h)
- Wind Bearing (degrees)
- Visibility (km)
- Pressure (millibars)
- Daily Summary

### Data Preparation

Since the assignment requires daily weather observations, the original hourly data was converted into daily averages.

The following four features were selected:

- Temperature
- Humidity
- Wind Speed
- Pressure

After aggregation, the dataset contains approximately 4,018 daily records.

## 3. Technologies and Libraries

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 4. Project Workflow

### Part A: Data Understanding and Preprocessing

- Loaded and explored the Weather History dataset.
- Displayed the first 10 records and examined dataset structure.
- Checked for missing values.
- Converted hourly weather observations into daily averages.
- Selected temperature, humidity, wind speed and pressure as input features.
- Handled missing values using interpolation.
- Visualised daily temperature trends.
- Explored feature distributions and correlations.
- Normalised weather data using MinMaxScaler.
- Created time-series input sequences using the previous 14 days of weather observations.
- Split the data chronologically into training, validation and testing sets.

### Part B: SimpleRNN Model Development

Developed a SimpleRNN model using TensorFlow and Keras.

**Model architecture:**

- Input layer accepting 14 days of historical weather data.
- SimpleRNN layer with 64 units and tanh activation.
- Dropout layer with a rate of 0.2.
- Dense layer with 32 neurons and ReLU activation.
- Output Dense layer with one neuron for temperature prediction.

**Model configuration:**

- Optimiser: Adam
- Loss function: Mean Squared Error (MSE)
- Evaluation metric: Mean Absolute Error (MAE)
- Batch size: 32
- Maximum epochs: 50
- Early stopping to help prevent overfitting.
- Model checkpointing to save the best-performing model.

### Part C: Model Evaluation and Forecasting

Evaluated the trained model using the test dataset.

The evaluation includes:

- Root Mean Squared Error (RMSE).
- Mean Absolute Error (MAE).
- R² Score.
- Comparison of actual and predicted temperatures.
- Visualisation of training and validation loss.
- Forecasting the next seven days of temperature.
- Visualisation of historical temperatures alongside future predictions.

For the seven-day forecasting exercise, future humidity, wind speed and pressure are assumed to remain at their latest observed values.

## 5. Model Performance

*To be updated after completing model training and testing.*

| Evaluation Metric | Result |
|---|---|
| Test RMSE | 1.9324 °C |
| Test MAE | 1.4811 °C |
| Test R² Score | 0.9477 |

## 6. Project Files

- `Weather Temperature Prediction.ipynb` – Jupyter Notebook containing data exploration, preprocessing, model development, training and evaluation.
- `weatherHistory.csv` – Original weather dataset.

## 7. Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding time-series forecasting problems.
- Processing and analysing historical weather data.
- Converting hourly observations into daily records.
- Handling missing values and normalising numerical data.
- Creating sequential datasets for recurrent neural networks.
- Building and training SimpleRNN models using TensorFlow and Keras.
- Applying dropout and early stopping.
- Evaluating regression models using RMSE, MAE and R².
- Generating multi-step temperature forecasts.

## 8. Conclusion

This project demonstrates the application of Recurrent Neural Networks for weather temperature prediction using historical time-series data.

By using the previous 14 days of weather observations, the SimpleRNN model learns patterns in historical weather measurements to estimate the next day's temperature.

The project provides practical experience in time-series preprocessing, recurrent neural network development, model evaluation and future temperature forecasting.
