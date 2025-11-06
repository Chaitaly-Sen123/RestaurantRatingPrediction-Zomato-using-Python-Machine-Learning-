📘 Project Overview

The aim of this project is to predict restaurant ratings based on various business, location, and service-related attributes such as price range, cuisines, online delivery options, and votes.
This project helps restaurant aggregators and owners understand what factors drive higher customer ratings, enabling them to make data-driven improvements in their service and pricing strategy.

📊 Dataset Description

Data Source: Zomato Restaurant Dataset (public dataset)

Column Name	Description
Restaurant ID	Unique identifier for each restaurant
Restaurant Name	Name/brand of the restaurant
Country Code	Country in which the restaurant operates
City	City of operation
Address	Complete address of the restaurant
Locality	Area or region where the restaurant is located
Locality Verbose	Detailed locality description
Longitude / Latitude	GPS coordinates of the restaurant
Cuisines	Types of food offered
Currency	Currency used by the restaurant
Has Table Booking	Whether table booking is available (Yes/No)
Has Online Delivery	Whether online delivery is available (Yes/No)
Is Delivering Now	Whether the restaurant is currently delivering
Switch to Order Menu	Availability of order menu feature
Price Range	Price category (1 = Low, 4 = High)
Votes	Number of customer votes
Average Cost for Two	Typical cost for two people
Rating	Target variable (final customer rating)
🧠 Project Workflow

Data Cleaning & Preprocessing

Handled missing values and inconsistent text formatting

Encoded categorical variables (City, Cuisines, Locality)

Removed outliers in “Average Cost for Two” and “Votes”

Normalized numerical features

Exploratory Data Analysis (EDA)

Identified key patterns between Price Range, Votes, and Ratings

Discovered top cuisines and cities with higher ratings

Visualized relationships using matplotlib and seaborn

Feature Engineering

Derived new features such as “Has Delivery + Has Table Booking” interaction

Transformed cuisines column into cuisine count and popularity metrics

Model Building
Models Used:

DecisionTreeRegressor

RandomForestRegressor

GradientBoostingRegressor

AdaBoostRegressor

XGBRegressor

The performance of each model was compared using R² score, MAE, and RMSE.

Model Selection

XGBoost Regressor provided the highest accuracy and lowest error, making it the best-performing model for rating prediction.
