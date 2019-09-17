# This is my Wiki for ICP 4
# Topic: 
Hadoop Dependent Query Based NoSQL Database Hive
# Task
To use Hive to write SQL like queries in Hive.
# Configurations 
None other than the normal Cloudera setup 
# Features: 
HIVE 
# Question 1 
Create Hive Tables and Perform Queries for Use Case based on Petrol Data. 
## Creating the table:  
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.17.26%20PM.png)
## Loading the data:
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.17.14%20PM.png)
## In real life what is the total amount of petrol in volume  sold by every distributor?
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.18.59%20PM.png)
Input and output are in the same screenshot
## Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.22.20%20PM.png)
Input and output are in the same screenshot

## Find real-life 10 distributor name who sold petrol in the least amount.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%2010.12.27%20PM.png)
Input and output are in the same screenshot
## List all distributors who have this difference, along with the year and the difference which they have in that year.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.32.17%20PM.png)
Input and output are in the same screenshot

# Question 2 
Create Hive Tables and Perform Queries for Use Case based on Olympics Data. 
## Creating the table and Loading the data:  
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.39.37%20PM.png)
## Using the dataset list the total number of medals won by each country in swimming.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.42.22%20PM.png)
Input and output are in the same Screenshot
## Display real life number of medals India won year wise.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.44.16%20PM.png)
Input and output are in the same Screenshot

## Find the total number of medals each country won display the name along with total medals.
### Input
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.46.15%20PM.png)
### Output:
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.46.26%20PM.png)
## Find the real life number of gold medals each country won.
### Input 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%2010.13.36%20PM.png)
### Output 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%2010.13.44%20PM.png)
## Which country got medals for Shooting, year wise classification?
### Input
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.53.05%20PM.png)
### Output
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%206.53.15%20PM.png)

# Question 3
Create Hive Tables and Perform Queries for Use Case based on Movielens 
Create 3 tables called movies, ratings and users. Load the data into tables.
### Input
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%207.02.51%20PM.png)
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%207.08.31%20PM.png)
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%207.08.46%20PM.png)
### Output 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%207.11.23%20PM.png)

## For movies table: List all movies with genre of movie is “Action” and “Drama”
### Input: 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%207.19.59%20PM.png)
## Output:
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%207.20.18%20PM.png)
## For Ratings table: List movie ids of all movies with rating equal to 5 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%207.22.38%20PM.png)
Input and output are in the same screen shot. The input is the last line and the output is the lines above. The Query returned 13,000 rows so I could not scroll back up to my input. 
## Find top 11 average rated "Action" movies with descending order of rating.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%204/Documentation/Screen%20Shot%202019-09-16%20at%207.44.37%20PM.png)
Input and output are in the same screenshot.

# Limitations: 
NONE
# References:
https://www.ukdataservice.ac.uk/media/604456/hiveworkshoppractical.pdf 
# Contributions: 
Worked With Micheal Homer and Nathanael Goertzen 