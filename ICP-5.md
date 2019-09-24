# This is my Wiki for ICP 5
# Topic: 
Hadoop and SQL Transfer Tool -Sqoop
# Task
To Use Sqoop to import and export MySQL Tables to HDFS.To Create Hive Tables through HQL Script, then Use Sqoop to import and export tables to Relational Databases. And to perform three queries from databases onto created tables. 

# Configurations 
Basic Cloudera install
# Features: 
Sqoop, Hive, and MySQL. 
# Part 1 
The first thing was to create a new Database called DB1. Then to create a new table acad. Next was to load values into that table and display that they were there.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%203.28.02%20PM.png)
Next was to import that sql table into hive.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%203.32.42%20PM.png)
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%203.33.05%20PM.png)
Next was to list the files in hadoop and see that our table was there.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%203.35.25%20PM.png)
Next was to import the SQL table into a specific hadoop directory.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%203.44.57%20PM.png)
Showing that the data was in fact there.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%203.45.27%20PM.png)
Next Was to Export the data from hadoop into a new mysql table.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%204.12.25%20PM.png)
Before executing the command above first I had to create a new table called acad2. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%204.13.31%20PM.png)
Next was to show that the data was exported to that table.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%204.12.36%20PM.png)
# Part 2
Next was to comment out 3 lines in the file and change the file path to the correct location and then execute the script. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%205.13.08%20PM.png)
Output from the script 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%205.13.48%20PM.png)
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%205.15.12%20PM.png)
Next was to create a table in Hive and then displaying it.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%205.27.56%20PM.png)
Next was to load data into it from an existing table in hive and then display it.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%205.29.22%20PM.png)
Next was to create a table in mysql called empNew.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%205.31.40%20PM.png)
Next was to export the data from hadoop into mysql.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%205.33.23%20PM.png)
output from command.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%205.33.30%20PM.png)
Displaying that the data was there.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%205.34.37%20PM.png)
  
# Part 3 
Next was to create a table in hive using the provided csv files. I chose dividends. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%206.08.54%20PM.png)
And then to load the data into it.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%206.09.09%20PM.png)
Displaying the table.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%206.09.21%20PM.png)
Next was to create the same table in mySql.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%206.13.19%20PM.png)
Next was to export the data from hive into the mySQL table.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%206.15.37%20PM.png)
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%206.15.49%20PM.png)
Showing the data is there.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%206.16.38%20PM.png)

## Query 1
The first query was to use some sort of Statistics. I choose to do the overall average of the dividend returns. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%206.19.40%20PM.png)
## Query 2
The second Query was to use some sort of WordCount. I chose to do a grouping of the average return for each year. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%2011.47.10%20PM.png)
## Query 3
The third Query was to Identify a pattern in some way. I choose to return all the dividends that were more than .025 and then order them by DESCing order based on year. This way they could see the dates where you made more than .025%.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-23%20at%2011.53.29%20PM.png)

# Limitations: 
NONE
# References:
None. 
# Contributions: 
Worked by myself.