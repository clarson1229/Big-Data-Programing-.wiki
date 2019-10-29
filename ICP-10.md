# This is my Wiki for ICP 10
# Topic: 
Data Frame and SQL
# Task
1. To Import the dataset and create data frames directly on import. 
2. To save data to file.
3. To Check for Duplicate records in the dataset.
4. To Apply Union operation on the dataset and order the output by CountryName alphabetically. 
5. To Use Groupby Query-based on treatment.
6. To Apply the basic queries related to Joins and aggregate functions (at least 2)
7. To write a query to fetch 13th Row in the dataset.
# Configurations 
Pyspark configured and set up. 
# Features: 
DataFrames & SQL in Scala/Pyspark

Source code[Here](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%2010)
# Question 1 
I imported the data set and in the process also created the data frame.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2010/Documentation/Screen%20Shot%202019-10-28%20at%207.24.41%20PM.png)
# Question 2 
Using the .write()
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2010/Documentation/Screen%20Shot%202019-10-28%20at%207.25.50%20PM.png)
# Question 3 
I did a .count on the original dataset to get a number. Then call the .dropDuplicates() and save that to a value. By comparing the two counts on the values if there are differnet then we have duplicates. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2010/Documentation/Screen%20Shot%202019-10-28%20at%207.25.57%20PM.png)
# Question 4 
For this one I first manually split the original dataset file in half. Then I create two dataframes and do a unionAll() on it. The .Count() allow me to know if the final .count of the unioned files.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2010/Documentation/Screen%20Shot%202019-10-28%20at%207.26.07%20PM.png)
# Question 5
I call a .grouby() on the dataframe giving it a column. I had to add a .count becuase the .show() would not work without an aggregate function attached. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2010/Documentation/Screen%20Shot%202019-10-28%20at%207.26.14%20PM.png)
# Question 6 
These are my two queries on the data. The first returns a count of all the countries grouped by country. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2010/Documentation/Screen%20Shot%202019-10-28%20at%207.26.22%20PM.png)

The second one gets the average age grouped by state. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2010/Documentation/Screen%20Shot%202019-10-28%20at%207.26.28%20PM.png)
# Question 7 
By calling a .collect() and specifying it to give us the 13th element 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2010/Documentation/Screen%20Shot%202019-10-28%20at%207.26.42%20PM.png)

# Limitations: 
The size of the file will determine if the machine runs out of memory. 
# References:
https://jaceklaskowski.gitbooks.io/mastering-spark-sql/spark-sql-aggregate-functions.html
# Contributions: 
Worked With Micheal Homer and Nathanael Goertzen 