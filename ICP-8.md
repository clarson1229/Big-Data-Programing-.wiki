# This is my Wiki for ICP 8
# Topic: 
Apache Spark
# Task
Install and configure Apache Spark. Then to use map-reduce to show interesting use cases and get familiar with the software.  
# Configurations 
Apache Spark installed, Scala installed, and Intelli J installed. 
# Features: 
Apache Spark, Scala

[Source Code](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%208/Source%20code%20)
# Question 1 
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 
# Input:  
We used the following dataset as an [Input](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%208/Source%20code%20/WordCount%201/input.txt)

The class I created was made to output the frequency of each word in the input file. It first creates a spark object then reads in the input and does a flat map on the whole text file. This is done by splitting each line on the spaces. Next, I get a count on the number of words in the data set. Then I map the words with the number of times that word appears and then sort it by key. After that, I map the calculated frequency to the word. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%208/Documentation%20/Screen%20Shot%202019-10-14%20at%208.39.32%20PM.png)
# Output:
We got the following result. 

![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%208/Documentation%20/Screen%20Shot%202019-10-14%20at%208.39.38%20PM.png)
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%208/Documentation%20/Screen%20Shot%202019-10-14%20at%208.39.41%20PM.png)

# Question 2 
Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.
# Input:  
We used the same dataset as above. [Input](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%208/Source%20code%20/WordCount%201/input.txt)

The class we created does a word count of all the words but uses partitions and is sorted in the end. It first creates a spark object then reads in the input and does a flat map on the whole text file. This is done by splitting each line on the spaces. Next, it maps each word to the number 1, Then partitions the map into 3. It then reduces by key adding the values as it goes creating the count. It is then sorted after it is reduced. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%208/Documentation%20/Screen%20Shot%202019-10-14%20at%208.44.31%20PM.png)

# Output:
We got the following result. 

![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%208/Documentation%20/Screen%20Shot%202019-10-14%20at%208.44.39%20PM.png)
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%208/Documentation%20/Screen%20Shot%202019-10-14%20at%208.44.52%20PM.png)
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%208/Documentation%20/Screen%20Shot%202019-10-14%20at%208.44.57%20PM.png)
# Limitations: 
NONE
# References:
https://www.toptal.com/spark/introduction-to-apache-spark 
# Contributions: 
Worked With Micheal Homer and Nathanael Goertzen 