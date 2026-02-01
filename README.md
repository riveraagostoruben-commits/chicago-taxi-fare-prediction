Chicago Taxi Fare Prediction

This project utilizees the Chicago Taxi dataset to build a machine learning model capable of predicting trip fares.
By analyzing over 31,000 trips from the dataset, the project shows the relationship between trip distance, duration,
and  the final cost, which trains the linear regression model that predicts the fare calulation used in Chicago.

Dataset

The data set contains 31,694 records
- TRIP_MILES: Distance traveled per trip
- TRIP_Seconds: Duration of the trip in seconds
- FARE: The total fare charged for the trip
- COMPANY: The taxi service provider
- PAYMENT: Method of payment

Machine Learning

- Exploratory Data Analysis
- Feature Engineering
- Model Training

Experiment & Result

Experiment 1: Baseline Model
- Feature: TRIP_MILES
- Hyperparameters: Learning Rate: 0.001, Epochs: 20, Batch Size: 50

Experiment 2: Hyperparameter Tuning
- Testing the different learning rates
- Observation: High learning rates caused the loss curve to oscilllate preventing convergence, while low rates require
  more epochs to reach the same result
Experiment 3:
- Features: TRIP_MILES and TRIP_MINUTES
- Final Learned Formula: FARE - 2.026 * TRIP_MILES + 0.143 * Trip_MINUTES + 3.823

Technologies
- Languages: Python
- Libraries: Keras, TensorFlow, Pandas, Numpy, Plotly, Seaborn
