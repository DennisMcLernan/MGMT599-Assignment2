###### **Model Overview**



Model Name: store\_sales\_model

Model Used: Linear Regression

Prediction: 14 days daily\_sales (8/1/2017 - 8/14/2017)

Data Used: 1/1/2013 - 7/31/2017





###### **Model Results**



Mean Absolute Error (MAE):  5,528.5023

Mean Squared Error (MSE):  64,025,309.9475

Mean Squared Log Error (MSLE):  7.2742

Median Absolute Error (MedAE):  3,803.3452

R2 Score:  0.3551

Explained Variance:  0.3551







###### **Model Features**



store\_nbr

EXTRACT(DAYOFWEEK FROM date) as day\_of\_week

EXTRACT(DAY FROM date) as day\_of\_month

store\_type

cluster

