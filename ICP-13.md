# This is my Wiki for ICP 13
# Topic: 
Graph Frames and GraphXAlgorithms
# Task
Install and configure Graph frames and Graphx and then implement built-in functions and algorithms to perform certain tasks. 
# Configurations 
Graph Frames installed with pyspark.
# Features: 
Pyspark, GraphFrames, GraphX
[Data Sets](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%2013/Data%20Sets)
[Source Code](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2013/Source%20Code/ICP%2013.ipynb)
# Question 1
Import the dataset as a CSV file and create data frames directly on import than create a graph out of the data frame created.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2013/Documentation%20/Screen%20Shot%202019-11-22%20at%209.44.05%20AM.png)
The first thing I did was to import all the necessary libraries that I will need. After the imports, I create path variables and then read from a CSV. I had to rename all column headers that contained a space in the name to have a dash instead because I found that the graph would not save without these columns renamed. After I have my data read into data frames I create my graph from my edges and vertices.
# Question 2 
Triangle Count
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2013/Documentation%20/Screen%20Shot%202019-11-22%20at%209.44.33%20AM.png)
I call Triangle count on my graph and after it runs I select the ID and then the count so that I can display the results. 
# Question 3 
Find Shortest Paths w.r.t. Landmarks
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2013/Documentation%20/Screen%20Shot%202019-11-22%20at%209.44.55%20AM.png)
For this one, I picked 3 Random station Ids and then pass them into the shortest path function. Then I call a .show() which displays my results. 
# Question 4 
Apply the Page Rank algorithm on the dataset.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2013/Documentation%20/Screen%20Shot%202019-11-22%20at%209.45.15%20AM.png)
For this one, I set my maxIter to 2 and then call page ranks on my data. After it runs I call a .show() to see my results. 
# Question 5 
Save graphs generated to a file.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2013/Documentation%20/Screen%20Shot%202019-11-22%20at%209.45.22%20AM.png)
For this one, I call .write on my graph for both edges and vertices which writes the dataset to the folder path I specified. The output is linked below. 
[Output ](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%2013/Output%20)

# Limitations: 
The size of the data set determines how long it runs for. 
# References:
https://blogs.oracle.com/datascience/graph-computations-with-apache-spark
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-python.html

# Contributions: 
Worked With Micheal Homer and Nathanael Goertzen 