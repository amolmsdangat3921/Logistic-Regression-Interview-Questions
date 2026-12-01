# Logistic-Regression-Interview-Questions

1. What is logistic regression, and how does it differ from linear regression ?
 
Answer: Logistic regression is a statistical model that predicts a binary output variable based on one or more input features.
It uses a sigmoid function to model the probability of the output variable, whereas linear regression predicts a continuous output variable. Linear Regression is used to predict continuous numerical values, whereas Logistic Regression is used for classification problems. Linear Regression predicts output using a linear equation, while Logistic Regression applies the sigmoid function to a linear combination of input features to estimate probabilities between 0 and 1. In credit risk modelling, Linear Regression is not appropriate for directly predicting binary loan default because its predictions are not restricted to the probability range. Logistic Regression is more suitable because it estimates the Probability of Default, which can subsequently be converted into a binary classification using an appropriate decision threshold.

2. How do you handle class imbalance in logistic regression?
   
Answer: Class imbalance can be handled by oversampling the minority class, under sampling the majority class, or using class weights.

3. What is the purpose of the sigmoid function in logistic regression?

Answer: The Sigmoid Function is a mathematical function that converts any real-valued input into an output between 0 and 1.
Its formula is 1 divided by 1 plus e raised to the power of negative z.In Logistic Regression, we first calculate a linear combination of input features. We then apply the Sigmoid Function to convert that linear score into an estimated probability. This makes Logistic Regression suitable for binary classification problems such as loan default prediction, fraud detection and customer churn prediction.
We can then apply a decision threshold to classify observations into Class 0 or Class 1.

Reason	                  Explanation
Probability conversion	  Converts unrestricted scores into values between 0 and 1
Binary classification	   Helps predict Class 0 or Class 1
Smooth function	         Provides a continuous, differentiable mathematical function
Interpretability	        Allows model outputs to be interpreted as estimated probabilities, subject to calibration

7. How do you interpret the coefficients of a logistic regression model?
   
Answer: The coefficients represent the change in the log-odds of the output variable for a one-unit change in the input feature.


9. What is the concept of odds and odds ratio in logistic regression?

Answer:Odds represent the probability of an event occurring divided by the probability of it not occurring.
The odds ratio represents the change in odds for a one-unit change in the input feature.





