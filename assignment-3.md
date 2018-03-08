CS5590/490-Python/DeepLearning




ASSIGNMENT-3





Mohammad Mohsin Ali
16246618
Class ID: 26









 
**Author:** Mohammad Mohsin ali
**Objective:** Get familiar with python
**Features: ** 
The objective is to implement the lab task of finding difference between logistic regression and linear regression, support vector machine classification, display lemmatization and k nearnest
**Configuration:** 
	Python 3.6.4

**IDE:** JetBrains PyCharm community Edition 2017.3.3
Numpy 1.14.0

**Input/output :** 

**1.** difference between logistic regression
1. `from sklearn import datasets`
1. `import matplotlib.pyplot as pt`
1. `from sklearn.discriminant_analysis import LinearDiscriminantAnalysis`
1. `s = datasets.load_iris()`

1. `a = s.data`
1. `b = s.target`
1. `target_names = s.target_names`
1. `da = LinearDiscriminantAnalysis(n_components=2)`
1. `X = da.fit(a, b).transform(a)`
1. `c = ['blue', 'red', 'black']`
1. `for color, k, target_name in zip(c, [0, 1, 2], target_names):`
1.     `pt.scatter(X[b == k, 0], X[b == k, 1], alpha=.5, color=color,`
1.                 `label=target_name)`
1. `pt.title('Linear Discriminatant Analysis of IRIS dataset')`
1. `pt.legend(loc='best', shadow=False, scatterpoints=1)`
1. `pt.show()`
 `we get output as and explanation,`
`lda is mostly categorization when compared to logistic regression is used in uneven ratio’s`

 `![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%203/images/x1.PNG)`

`**2.** support vector machine classification `
1. `from sklearn import datasets,metrics `
1. `from sklearn import svm `
1. `from sklearn.model_selection import train_test_split `

1. `s=datasets.load_iris() `
1. `a=s.data `
1. `b=s.target`
1. `a_train,a_test,b_train,b_test=train_test_split(a,b,test_size=0.20) `
1. `model_linear=svm.SVC(kernel='linear') `
1. `b_predict = model_linear.fit(a_train,b_train).predict(a_test) `
1. `print(' Linear Kernel ',(model_linear.score(a,b))) `
1. `print('\n','Linear Kernel accuracy ', metrics.accuracy_score(b_test,b_predict)) `
1. `d=svm.SVC(kernel='rbf') `
1. `b_rbf = d.fit(a_train,b_train).predict(a_test) `
1. `print('\n','rbf kernel ',(d.score(a,b))) `
1. `print('\n','rbf kernel accuracy: ', metrics.accuracy_score(b_test,b_rbf))`

the outputs and explanation is
rbf is better for non linear problems where as kinear kernel works best for data sets.rbf is used here
 
![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%203/images/x2.PNG)

**3**.lemetizaion
1. `import nltk`
1. `from nltk.tokenize import sent_tokenize,word_tokenize`
1. `from nltk.util import ngrams`
1. `from collections import Counter`
1. `from nltk.stem import WordNetLemmatizer`

1. `f= (open('input.txt').read())`
1. `z = sent_tokenize(f)`
1. `word_token = []`
1. `for a in z:`
1.     `word_token.append(word_tokenize(f))`

1. `l = []`
1. `Lm=WordNetLemmatizer()`
1. `for i in word_token:`
1.     `for x in i:`
1.         `l.append(Lm.lemmatize(x,'v'))`
1. `print('lemmatizing words, we get: ', l)`


1. `b = []`
1. `biagram_logic = ngrams(l,2)`
1. `for j in biagram_logic:`
1.     `b.append(j)`
1. `print('\n','biagram solution is :', b)`

1. `count = nltk.FreqDist(b)`
1. `freq= []`
1. `for i, j in count.items():`
1.     `freq.append((i,j))`
1. `print('\n', 'bigrams and frequencies are: ',freq)`
1. `common5= []`
1. `common5=count.most_common(5)`
1. `print('\n','repeated bi-grams are: ',common5)`
1. `text = []`
1. `for i in common5:`
1.     `text.append(i[0])`
1. `print('common 5 bigram :',text)`
1. `list=[]`
1. `for i in f.splitlines():`
1.     `for m in range(5):`
1.         `if text[m][0] in i.split() and text[m][1] in i.split():`
1.             `list.append(i)`

1. `print(' sentences contain 5 common: ',list)`

the outputs and explanation is,
we are implementing lemmatization and then the performing various tasks required
 ![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%203/images/x3.PNG)

**4**.views on k nearest algorithm and explanation.
When k is bigger it is computationally expensive, and middle may suffer offer fitting and when k is smaller it may be underfitting. We have make sure k is bigger to avoid cv error and smaller to reduce computational complexity.








**Deployment:** 
1.	Save the file in your computer
2.	Install Python 3.6.4 and PyCharm IDE on your machine.
3.	click open-files -location of the saved folder on pycharm.
4.	Make sure the code running has .py extension.
5.	Right click on the code screen and then click on run .
6.	Enter input to see output.

**limitation** 
1.Task 2 runs for only certain datasets, and doesn’t run for boston etc . 


 







References
•	https://stackoverflow.com/
•	https://www.tutorialspoint.com/python3/python_classes_objects.htm
•	https://stats.stackexchange.com/questions/126051/choosing-optimal-k-for-knn
