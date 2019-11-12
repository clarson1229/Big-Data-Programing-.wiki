# This is my Wiki for ICP 12
# Topic: 
Graph Frames and GraphX

# Task
Configure Pyspark to use Graph Frames. Then implement basic commands on provided dataSet.

# Configurations 
Graph Frames Installed with Pyspark 
# Features: 
Graph Frames and GraphX, Pyspark 
[Source Code](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%2012)
[Input Data](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%2012/Input)

# Question 1 
- Import the dataset as a CSV file and create data frames directly on import then create a graph out of the data frame created.
- Remove duplicates
- Name Columns
We did all three of these steps in one line of code. Above this is all of my import statements that bring in the required libraries. First, the file is read in as a csv. Then I change the column names to fit the required parameters for GraphFrames. I then drop all the duplicates.  
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%207.42.10%20PM.png)
I then take both data frames I created and create my graph.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%208.08.16%20PM.png)
# Question 2 
Concatenate chunks into list & convert to DataFrame
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%207.42.15%20PM.png)
Here I concatenate the lat and long into a new column and then drop the lat and long column.
# Question 5
Output DataFrame
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%207.42.23%20PM.png)
Using the above command I output my modified data frames to a folder.
[Output Data](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%2012/Output)

# Question 6
Create Vertices
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%207.42.41%20PM.png)
Using the above command I create my vertices. This is done by renaming the vetex Id colum to ID from station_id. 
# Question 7
Show some Vertices 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%207.42.58%20PM.png)
I display my vertices using a .show()
# Question 8
Show some Edges
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%207.43.38%20PM.png)
I display my edges using a .show()
# Question 9
Show Vertex in-Degree
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%207.43.47%20PM.png)
I display my vertices using a .indegrees and .show()
# Question 10
Show Vertex out-Degree
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%207.43.52%20PM.png)
I display my vertices using a .outdegrees and .show()
# Question 11
Apply the motif Findings.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2012/Documentation/Screen%20Shot%202019-11-11%20at%207.44.02%20PM.png)
I did a bi-directional search on the data and then display the results.
# Limitations: 

# References:
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-python.html 
https://graphframes.github.io/graphframes/docs/_site/user-guide.html
# Contributions: 
Worked With Micheal Homer and Nathanael Goertzen 