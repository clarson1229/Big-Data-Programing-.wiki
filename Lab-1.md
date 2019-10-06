Team ID: 2

Member 1: Micheal Homer
Class ID: 10

Member 2: Nathanael Goertzen
Class ID: 9

Member 3: Connor Larson
Class ID: 17
***
Source Code: [Here](https://github.com/clarson1229/Big-Data-Programing-/tree/master/Lab%201/Source%20Code%20) 
Video: LINK 
***
## Introduction 
This Lab deals with using Hadoop and implementing a Map Reduce Algorithm to find common facebook friends. Then to use Map Reduce to do some analytics on a youtube data set. The last part was to use hive to do queries on some data. 
# Question 1 
Implement a MapReduce algorithm for finding Facebook's common friends problem and run the MapReduce job on Apache Hadoop. Show your implementation through the MapReduce diagram. 
## Approach
We first created a data set like the given example in the format of Friend 1 -> Friends of Friend 1. We separated the friends by commas to make mapping easier. The mapper creates sets of pairs of friends as a key and the rest of the friends from the line as the value. In the reducer, we used sets and then only retain the ones that both present in the two sets. 
## Workflow 
First was to create the mapper class which is shown below. Our mapper creates sets of pairs of friends as a key and the rest of the friends from that line into the value. An example would be A-> B,C,D gets mapped as A,B -> C,D.
### Mapper Class 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%203.33.47%20PM.png)
Next was the reducer class which is shown below. Our Reducer first creates an empty set. It then adds the first element to the set. It then loops through doing set intersection using the retainAll() function. This gives our final result. 
### Reducer Class 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%203.33.59%20PM.png)
The last part to write was the main class shown below. Here we assign the jobs to mapper and reducer. This part executes our algorithm.
### Main Class 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%203.34.06%20PM.png)
### Final output 
This was our Final output result 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%2011.07.43%20PM.png)
## Data Set 
The Data Set we used to test our algorithm. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%202.58.20%20PM.png)
## Evaluation 
Hadoop is an efficient system that can find common facebook friends quickly with a relatively simple algorithm that can be scaled. 
## Conclusion 
Here is our diagram of the MapReduce Algorithm.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%2011.26.57%20PM.png) 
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