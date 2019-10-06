Team ID: 2
Member 1: Micheal Homer
Class ID: 10

Member 1: Nathanael Goertzen
Class ID: 9

Member 1: Connor Larson
Class ID: 17
***
Source Code: [Here](https://github.com/clarson1229/Big-Data-Programing-/tree/master/Lab%201/Source%20Code%20) 
Video: LINK 
***
# Question 1 
Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop. Show your implementation through MapReduce diagram. 
## Approach
We first created a data set like the given example in the format of Friend 1 -> Friends of Friend 1. We seperated the friends by commas to make mapping easier. The mapper creates sets of pairs of friends as a key and the rest of the frinds from the line as the value. In the mapper we used sets and then only retian the ones that both present in the two sets. 
## Workflow 
### Mapper Class 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%203.33.47%20PM.png)
### Reducer Class 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%203.33.59%20PM.png)
### Main Class 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%203.34.06%20PM.png)
## Data Set 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%202.58.20%20PM.png)
## Evaluation 
## Conclusion 
***
# Question 2 
Implement MapReduce algorithm to perform analysis on Youtube dataset.
## Approach
## Workflow 
Problem Statement1: 
Find out what are the top 5 categories with maximum number of videos uploaded.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%203.16.15%20PM.png)
Problem Statement2:
Find the top 10 rated videos on youtube.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%203.15.46%20PM.png)
## Data Set 
https://umkc.app.box.com/s/69u5uxkf8v703cqco7tik453izhfg2gu 
## Evaluation 
## Conclusion 
***
# Question 3 
## Approach
## Workflow 
## Data Set 
## Evaluation 
## Conclusion 

# References 
http://stevekrenzel.com/finding-friends-with-mapreduce 