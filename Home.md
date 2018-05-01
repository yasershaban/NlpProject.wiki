Welcome to the Nlp Project wiki!

Abstract
========
This project for NLP in FCIH That classify news paper to categories [business, entertainment, sport, politic, tech] using BBC_DataSet_News_Classification using nltk, sklearn, numpy, pandas

Data set
=========
The dataset is from BBC_Dataset_News_Classification
link : https://raw.githubusercontent.com/suraj-deshmukh/BBC-Dataset-News-Classification/master/dataset/dataset.csv


Methodology
===========
we relied on two classifiers and they are "SDGClassifier" and Naïve-Bayes
The difference between them :
Naïve Bayes: Model assumes all the features are conditionally independent .so, if some of
the features are dependent on each other (in case of a large feature space), the prediction
might be poor.
You can use Naïve Bayes classification algorithm with a small data set but precision and recall will keep
very low
Naïve Bayes: Model assumes all the features are conditionally independent .so, if some of
the features are dependent on each other (in case of a large feature space), the prediction
might be poor.
Works well even with less training data, as the estimates are based on the joint density
function.

SDGClassifier
Stochastic gradient descent (often shortened to SGD), also known as incremental
gradient descent, is a stochastic approximation of the gradient descent optimization and
iterative method for minimizing an objective function that is written as a sum of
differentiable functions . In other words, SGD tries to find minima or maxima by iteratio n
The advantages of Stochastic Gradient Descent are:
Efficiency .
Ease of implementation (lots of opportunities for code tuning).
The disadvantages of Stochastic Gradient Descent include:
SGD requires a number of hyperparameters such as the regularization parameter
and the number of iterations.
SGD is sensitive to feature scaling.

Results
========
('NaiveBayes', '0.952808988764045')
               precision    recall  f1-score   support

     politics       0.97      0.94      0.96       115
        sport       0.98      0.89      0.93        72
         tech       0.85      0.99      0.91        76
     business       0.98      1.00      0.99       102
entertainment       0.97      0.94      0.96        80

  avg / total       0.96      0.95      0.95       445

('NaiveBayes Using Pipline', '0.946067415730337')
               precision    recall  f1-score   support

     politics       0.97      0.93      0.95       115
        sport       0.98      0.86      0.92        72
         tech       0.85      0.99      0.91        76
     business       0.96      1.00      0.98       102
entertainment       0.96      0.94      0.95        80

  avg / total       0.95      0.95      0.95       445

/usr/local/lib/python2.7/dist-packages/sklearn/linear_model/stochastic_gradient.py:117: DeprecationWarning: n_iter parameter is deprecated in 0.19 and will be removed in 0.21. Use max_iter and tol instead.
  DeprecationWarning)
('SGDClassifier', '0.9640449438202248')
               precision    recall  f1-score   support

     politics       0.98      0.93      0.96       115
        sport       0.94      0.94      0.94        72
         tech       0.91      0.97      0.94        76
     business       0.99      1.00      1.00       102
entertainment       0.97      0.97      0.97        80

  avg / total       0.96      0.96      0.96       445

Discussion
=============
The accuracy look better for SGDClassifier and faster in resulting by the way.

============================================
FCIH-Team