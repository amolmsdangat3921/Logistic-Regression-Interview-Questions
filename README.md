# Logistic-Regression-Interview-Questions

1. What is logistic regression, and how does it differ from linear regression ?
 
Answer: Logistic regression is a statistical model that predicts a binary output variable based on one or more input features.
It uses a sigmoid function to model the probability of the output variable, whereas linear regression predicts a continuous output variable. Linear Regression is used to predict continuous numerical values, whereas Logistic Regression is used for classification problems. Linear Regression predicts output using a linear equation, while Logistic Regression applies the sigmoid function to a linear combination of input features to estimate probabilities between 0 and 1. In credit risk modelling, Linear Regression is not appropriate for directly predicting binary loan default because its predictions are not restricted to the probability range. Logistic Regression is more suitable because it estimates the Probability of Default, which can subsequently be converted into a binary classification using an appropriate decision threshold.

2. How do you handle class imbalance in logistic regression?
   
Answer: Class imbalance can be handled by oversampling the minority class, under sampling the majority class, or using class weights.
In credit risk modelling, class imbalance is common because the number of non-default customers is generally much higher than the number of default customers. I first analyze the target variable distribution and establish a baseline Logistic Regression model. Then I experiment with different techniques, such as class weighting using class_weight='balanced', random oversampling, undersampling and SMOTE. I also adjust the classification threshold based on business requirements to improve the detection of potential defaulters.
For evaluation, I don't rely only on accuracy. I consider precision, recall, F1-score, ROC-AUC, PR-AUC and the KS statistic.
Finally, I validate the model on an untouched test dataset and check probability calibration to ensure that the predicted Probability of Default is reliable.

3. What is the purpose of the sigmoid function in logistic regression?

Answer: The Sigmoid Function is a mathematical function that converts any real-valued input into an output between 0 and 1.
Its formula is 1 divided by 1 plus e raised to the power of negative z.In Logistic Regression, we first calculate a linear combination of input features. We then apply the Sigmoid Function to convert that linear score into an estimated probability. This makes Logistic Regression suitable for binary classification problems such as loan default prediction, fraud detection and customer churn prediction.
We can then apply a decision threshold to classify observations into Class 0 or Class 1.

Reason	                  Explanation
Probability conversion	  Converts unrestricted scores into values between 0 and 1
Binary classification	   Helps predict Class 0 or Class 1
Smooth function	         Provides a continuous, differentiable mathematical function
Interpretability	        Allows model outputs to be interpreted as estimated probabilities, subject to calibration

4. How do you interpret the coefficients of a logistic regression model?
   
Answer: The coefficients represent the change in the log-odds of the output variable for a one-unit change in the input feature.


5. What is the difference between Binary, Multinomial and Ordinal Logistic Regression?

Answer: Logistic Regression can be divided into three major types based on the target variable.
Binary Logistic Regression is used when the target has two classes, such as loan default and non-default.
Multinomial Logistic Regression is used when there are more than two classes without any natural ordering, such as personal loan, home loan and vehicle loan. Ordinal Logistic Regression is used when there are more than two classes with a meaningful order, such as low, medium and high credit risk. Binary Logistic Regression generally uses the sigmoid function, Multinomial Logistic Regression uses the softmax function, and Ordinal Logistic Regression commonly uses a cumulative logistic model.


6. What is the concept of odds and odds ratio in logistic regression?

Answer:Odds represent the probability of an event occurring divided by the probability of it not occurring.
The odds ratio represents the change in odds for a one-unit change in the input feature.



