       PYTHON/DEEP LEARNING 
		     Lab Assignment -1


           UMKC







Name-Mohammad Mohsin Ali
Id-16246618
Class Id -26

Task: To validate the password. Find the longest, shortest, reverse and middle words of the string. To find the sum of triplets which return value 0. To find common and uncommon strings in the list.

1. validating the password
OUTPUT
![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%201/code/images/1.jpg)

IMPLEMENTATION 
A regular expression specifies a set of strings that matches it,the functions in this module let you check if a particular string matches.Here we use loops along with re to meet password specifications 








2.shortest, longest, middle and reverse of a string
OUTPUT
![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%201/code/images/2.png)
 
IMPLEMENTATION
Here we are using functions to achieve output
a.
we split the string and append it into empty list and then sort it via length and print the last element 
![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%201/code/images/3.png) 
b.
we do similarly as above and then after finding the length we find (length -1)/2th element and print that element for odd length and print (length -2)/2 , length/2 for even length 
 ![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%201/code/images/4.png)
c.
here we split the string and then use [::-1]to find reverse of each word
 ![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%201/code/images/5.png)
Then finally we call all the functions to print the output
 
3.finding the triplets
OUTPUT

 ![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%201/code/images/6.png)
IMPLEMENTATION
In this program we use nested loops to select the first number, then second excluding already selected one and third from the remaining integers. We use If loop to make sure we meet our condition.
 


![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%201/code/images/7.png)





4.common and uncommon list
OUTPUT

 ![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%201/code/images/8.png)
IMPLEMENTATION
In this program we define two function to find common and uncommon elements between two lists.
Then we call the function
 
![](https://github.com/mohsin18/CS5590-PYTHON-SPRING-2018/blob/master/lab%20assignment%201/code/images/10.png)

Deployment
We open a new project and name it, load new python files to write the code and then execute selected python file. Enter input and check output.
Limitations
1.Entering password has limitation [ex space not accepted].
2.If two-word lengths are equal it returns first word in the list
References
https://www.geeksforgeeks.org/ https://stackoverflow.com/ 


