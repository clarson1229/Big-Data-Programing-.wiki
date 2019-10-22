# This is my Wiki for ICP 9
# Topic: 
Apache Spark II
# Task
Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark. And implement Depth First Search in Graph in Apache Spark. 
# Configurations 
Normal Apache Spark installed. 
# Features: 
Apache Spark. 
## Source [Code](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%209) 
# Question 1 
Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.
# Input:  
For our program, we first made a merge class. This function runs recursively. If either of the two lists is empty and the other has a value then that value is saved. If there are multiple values in the list then there is a comparison and the two values are merged accordingly. Our main method makes a spark context then parallelize our input list and do a .map on it converting each item into a list of one element. We then do a .reduce on giving it our merge function. We do not need to implement the outer mergesort function because the mapper takes care of this for us. We then feed our output into a file writer. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%209/Documentation%20/Screen%20Shot%202019-10-21%20at%207.32.44%20PM.png)
# Output:
Our output is listed below in sorted order. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%209/Documentation%20/Screen%20Shot%202019-10-21%20at%207.32.50%20PM.png)
# Question 2 
Implement Depth First Search in Graph in Apache Spark
# Input:  
For our program, we take the vertex and the list of traversed. If the node we are in is already in the list then it returns the list. if not it goes to the next neighboring node and adds that to our traversed list. We then reverse the list because it was backward because of the recursion We then feed our output into a file writer. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%209/Documentation%20/Screen%20Shot%202019-10-21%20at%207.56.26%20PM.png)
# Output:
Our output is listed below in sorted order.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%209/Documentation%20/Screen%20Shot%202019-10-21%20at%207.56.37%20PM.png)
# Limitations: 
NONE
# References:
https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13 
# Contributions: 
Worked With Micheal Homer and Nathanael Goertzen 