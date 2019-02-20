Name : Anusha Jasti

Class Id : 13
***


# Cross Validation:

We train our classifier on a dataset called training data. And when try to find accuracy on the training data the accuracy may be more but we cannot say the classifier is optimal because if we apply the same classifier on different data we may get low accuracy so we should find accuracy on test data. We can get the test data by using Cross Validation. It randomly selects some data as test data from the training data.

## Problem 1 :

The first Problem asked us to apply naive bayes classifier on a given data set and find the accuracy of that classifier. We have applied Naive bayes classifier by using sklearn package. Here we used GuassianNB classifier. We trained the classifier on training data and then predicted values for the test data. we found that the accuracy is 0.9. Naive bayes has an assumption that there is no relation between input feature set.

### Code & Output :

![](https://github.com/AnushaJasti/Python-ICP/blob/master/ICP4/Output/1.png?raw=true)

## Problem 2:

In this problem we used Linear Support vector classifier to classify the data. And we found that the accuracy is . In works better than Naive Bayes because it has no underlying assumption. The accuracy for this classifier is 0.933

### Code & Output :

![](https://github.com/AnushaJasti/Python-ICP/blob/master/ICP4/Output/2.png?raw=true)

## Problem 3:

In this problem we used Support vector classifier with rbf kernal option where it classifies the data in non linear fashion. The accuracy for this classifier is 0.966

### Code & Output :

![](https://github.com/AnushaJasti/Python-ICP/blob/master/ICP4/Output/3.png?raw=true)

