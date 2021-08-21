**Team Members:**
Saum Yazdani (Team Leader), Marcus Wong, Connor Bensyl

**Objective:**
We set out to create a machine learning interface that is able to predict a given stock ticker's price after a certain block of time (weekly/monthly/annual). We opted to use a linear regression and KNN regressor models to create 2 lines that predict a stock ticker's movement. The program is fully integrated with a free API that allows the user to enter any ticker to see the desired data.

**Outputs:**
![code p1](https://github.com/SaumYazdani/Python-ML-Final-Project/blob/main/code%20screenshots/c1.PNG)
![sc1](https://github.com/SaumYazdani/Python-ML-Final-Project/blob/main/screenshots/p1.PNG)

The first step is to ask the user for the desired time frame, and the desired stock ticker. The code creates the URL based off of the user's input, then sends a request to the API - this returns the raw data that our predictive model will use. The code then sends the data to the appropriate function (weekly/monthly/annual) and it displays the Linear Regression R^2 value along with the KNN Regressor R^2 value. 

![sc2](https://github.com/SaumYazdani/Python-ML-Final-Project/blob/main/screenshots/p2.PNG)

The weekly/monthly/annual functions are very similar, except they obviously use differing amounts of data to create the model. 

![c2](https://github.com/SaumYazdani/Python-ML-Final-Project/blob/main/code%20screenshots/c21.PNG)

We begin by setting our dataset to the data our API provided. We then drop all null values and begin isolating the adjusted close values (these will be the values our model will make predictions off of). We shift this data according to the predict time variable (for annual case, we use 120 days of data) - next we preform the training with a test size of .4

![c21](https://github.com/SaumYazdani/Python-ML-Final-Project/blob/main/code%20screenshots/c2.PNG)

We then remove any local outliers, and begin implementing the Linear Regression model on the data, along with the KNN model. The R^2 score is also outputted for both methods. The Linear Regression predicted values are also exported to a csv for the user's convenience (for optional further analysis). 

![c3](https://github.com/SaumYazdani/Python-ML-Final-Project/blob/main/code%20screenshots/c3.PNG)

Finally, we begin plotting the original data line, and both of the predicted data lines (KNN and Linear Regression). The program also has the ability to be re-run if the user chooses.

After running the program with Tesla's stock (TSLA), we get the following output.

![op11](https://github.com/SaumYazdani/Python-ML-Final-Project/blob/main/screenshots/p3.PNG)

Our chart showing all the results of our predictive models. The blue and cyan lines show the data that our API provided (the real data). The cyan line distinguishes the area where our machine learning actually took place.

![op12](https://github.com/SaumYazdani/Python-ML-Final-Project/blob/main/screenshots/p4.PNG)

The Linear Regression values our model predicted, exported to a csv.

![repl1](https://github.com/SaumYazdani/Python-ML-Final-Project/blob/main/screenshots/s6.PNG)

The replay function.






