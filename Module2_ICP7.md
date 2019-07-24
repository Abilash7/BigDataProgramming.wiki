# **Title: Spark MLlib**
Apache Spark MLlib is the Apache Spark machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, and underlying optimization primitives.

K-Means Algorithm: K-means clustering is a clustering algorithm that aims to partition n observations into k clusters. There are 3 steps: Initialisation – K initial “means” (centroids) are generated at random. Assignment – K clusters are created by associating each observation with the nearest centroid.

* Here we are using diabetics dataset.
* Creating a feature vector using vector assembler
* Using the scalar model to normalize the entire dataset 

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_K-Means.PNG?raw=true)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_K-Means_Output1.png?raw=true)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_K-Means_Output2.png?raw=true)

Logistic Regression: Logistic regression is a statistical model that in its basic form uses a logistic function to model a binary dependent variable, although many more complex extensions exist. In regression analysis, logistic regression (or logit regression) is estimating the parameters of a logistic model (a form of binary regression).

Linear Regression: In statistics, linear regression is a linear approach to modeling the relationship between a scalar response (or dependent variable) and one or more explanatory variables (or independent variables).
* Here we are using auto dataset.
* We are creating test and train dataframes and applying models on those dataframes using (0.8,0.2) as a split ratio.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_LiR.LoR.RF.NB.PNG?raw=true)

Logistic Regression Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_LogisiticRegression.png)

Linear Regression Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_LinearRegression.png)

Random Forest Algorithm: Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks that operates by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.

Naive Bayes: Naive Bayes is a simple technique for constructing classifiers: models that assign class labels to problem instances, represented as vectors of feature values, where the class labels are drawn from some finite set. There is not a single algorithm for training such classifiers, but a family of algorithms based on a common principle: all naive Bayes classifiers assume that the value of a particular feature is independent of the value of any other feature, given the class variable.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_LiR.LoR.RF.NB1.PNG?raw=true)

Random Forest Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_RFaccuracy.png?raw=true)

Random Forest Prediction:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_RandomForestPrediction.png)

Random Forest Summary:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_RandomForestSummary.png)

Naive Bayes Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP7/ICP7_NaiveBayesOutput.png)
