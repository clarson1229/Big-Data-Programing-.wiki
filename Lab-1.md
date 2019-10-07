Team ID: 2

Member 1: Micheal Homer
Class ID: 10

Member 2: Nathanael Goertzen
Class ID: 9

Member 3: Connor Larson
Class ID: 17
***
Source Code: [Here](https://github.com/clarson1229/Big-Data-Programing-/tree/master/Lab%201/Source%20Code%20) 
Video: https://www.youtube.com/watch?v=iqUmebgeehM&feature=youtu.be 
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
Implement MapReduce algorithm to perform analysis on the Youtube dataset.
## Approach 
We choose to use hive to query the data set to get the answers to the 2 problem statements. We chose this because it uses Map Reduce in its querying and provided a way to write queries on the data. First, we created a Hive table and then used the GUI from the Hue web interface to write queries on the data. 
## Workflow 
Problem Statement1: 
Find out what are the top 5 categories with the maximum number of videos uploaded.

For this problem, we employed a simple query ranking categories based on how many videos have been uploaded. Hive crunches the query using Map/Reduce and we obtain our results, ranked in descending order.

The following screenshot is both the query and the returned result. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%203.16.15%20PM.png)
Problem Statement2:
Find the top 10 rated videos on youtube.

For this problem, we investigated ways to find the top 10 YouTube videos. Sorting by the given average ranking will put videos with "5" at the top, however there exists a problem: if a video has just one "5" ranking, the average will be "5", whereas if a video with 1 million rankings averaging "4.99", it will not appear. This creates a problem, as the first video's "5" ranking is well within any margin of error. To solve this, we researched a Bayesian estimate, however many models of the Bayesian estimate require the formula to know the specific amount of each rating, which is not given in this dataset. In the end, we used a simple way to "float" the best videos to the top. We multiplied the average rating by the ratings given, where the average rating is greater than "4". This is to ensure a very popular, yet very controversial video does not end up in the list. The resulting query is shown below.

The following screenshot is both the query and the returned result. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-06%20at%2012.16.45%20AM.png)
## Data Set 
https://umkc.app.box.com/s/69u5uxkf8v703cqco7tik453izhfg2gu 
## Evaluation 
Hive offers an easy to use SQL like query platform to do analytics on large data sets. Its implementation of the map-reduce algorithm is what allows it to be so efficient with large data sets. It is also easier to use than writing your own Map Reduce algorithm. Instead, you use the already existing Map Reduce and write intuitive queries on that data.  This saves the user a lot of time to be more productive in writing analytical queries. 
## Conclusion 
Hive makes it easy for the person doing data analytics on large data sets by allowing them to spend more time on their queries instead of writing another Map Reduce Algorithm. It also allows them to query large data sets in an efficient manner. In doing this in a normal SQL database it would take more time, Hive allows it to be done in a timely fashion. 
***
# Question 3 
Create a Hive Table including Complex Data Types. Then Perform 10 intuitive questions in Dataset. 
## Approach
Our approach was to first Create a Hive Table, Load the data in and then make intuitive queries on the data set. 
## Workflow 
The first thing to do is to create a Hive Table to perform the queries on. There was one peculiarity with the dataset that needed to be taken into account. Instead of null values being blank, null values were defined by a ‘-‘ character. To account for this, we used ‘serialization.null.format’ property within the TBLPROPERTIES method to tell it to treat all ‘-‘ characters as a null value. After that, the rest of creating the tables was straight-forward. Queries were performed ranging from simple to cross-table look-ups and every query uses at least one built-in method. One thing to note is places where an IF statement was used inside of the count function. This was done because the COUNT function counts ALL entries in a column that aren’t NULL, however, we needed a count of all entries, as well as a count of all entries that are TRUE. The IF statement treats all values that aren’t TRUE as NULL, which then only counts the TRUE value

### Creating the Hero Information table
```sql
CREATE TABLE hero_information (
hero_id        INT,
hero_name      STRING,
gender         STRING,
eye_color      STRING,
race           STRING,
hair_color     STRING,
height         DECIMAL,
publisher      STRING,
skin_color     STRING,
alignment      STRING,
weight         DECIMAL
) row format delimited fields terminated by ',' stored as textfile
TBLPROPERTIES ('skip.header.line.count'='1','serialization.null.format' = '-');
```

### Creating Hero Powers table:
```sql
Create table hero_powers (
hero_name                 STRING,
agility                   BOOLEAN,
accelerated_healing       BOOLEAN,
lantern_power_ring        BOOLEAN,
dimensional_awareness     BOOLEAN,
cold_resistance           BOOLEAN,
durability                BOOLEAN,
stealth                   BOOLEAN,
energy_absorption         BOOLEAN,
flight                    BOOLEAN,
danger_sense              BOOLEAN,
underwater_breathing      BOOLEAN,
marksmanship              BOOLEAN,
weapons_master            BOOLEAN,
power_augmentation        BOOLEAN,
animal_attributes         BOOLEAN,
longevity                 BOOLEAN,
intelligence              BOOLEAN,
super_strength            BOOLEAN,
cryokinesis               BOOLEAN
) row format delimited fields terminated by ',' stored as textfile
TBLPROPERTIES ('skip.header.line.count'='1','serialization.null.format' = '-');
```

### Then to Load data into their tables.
```bash
Load data local inpath '/home/cloudera/Desktop/heroes_information.csv' into table hero_information;
```

```bash
Load data local inpath '/home/cloudera/Desktop/super_hero_powers.csv' into table hero_powers;
```

## The Queries
1. Average height of all super heroes with green eyes
```sql
SELECT AVG(height), eye_color FROM hero_information GROUP BY eye_color HAVING eye_color = 'green';
```
result:
![query 1 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query1.png)

2. Percent of all super heroes with weapons master, who also have marksmanship
```sql
SELECT COUNT(IF(marksmanship = TRUE, 1, NULL)) / COUNT(*) FROM hero_powers WHERE weapons_master = TRUE;
```
result:
![query 2 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query2.png)

3. Get counts for each hair color
```sql
SELECT COUNT(*), hair_color FROM hero_information GROUP BY hair_color;
```
result:
![query 3 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query3.png)

4. number of heroes who have stealth and energy absorption
```sql
SELECT COUNT(*) FROM hero_powers WHERE stealth = TRUE AND energy_absorption = TRUE;
```
result:
![query 4 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query4.png)

5. Per each gender, how many super heroes have super strength
```sql
SELECT COUNT(*), gender
FROM hero_information hi
JOIN hero_powers pow ON hi.hero_name = pow.hero_name
GROUP BY gender;
```
result:
![query 5 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query5.png)

6. What percent of good vs bad hero have intelligence as their super power
```sql
SELECT COUNT(IF(intelligence = TRUE, 1, NULL)) / COUNT(*), alignment
FROM hero_information hi
JOIN hero_powers pow ON hi.hero_name = pow.hero_name
GROUP BY alignment;
```
result:
![query 6 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query6.png)

7. What is the average weight of super heroes with flight
```sql
SELECT AVG(weight)
FROM hero_information hi
JOIN hero_powers pow ON hi.hero_name = pow.hero_name
WHERE pow.flight = TRUE;
```
result:

![query 7 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query7.png)

8. Name and publisher of all heroes with a lantern power ring
```sql
SELECT hi.hero_name, publisher
FROM hero_information hi
JOIN hero_powers pow ON hi.hero_name = pow.hero_name
WHERE lantern_power_ring = TRUE;
```
result:
![query 8 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query8.png)

9. Get all races with animal attributes
```sql
SELECT race
FROM hero_information hi
JOIN hero_powers pow ON hi.hero_name = pow.hero_name
WHERE animal_attributes = TRUE
GROUP BY race;
```
result:
![query 9 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query9.png)

10. get all hero names and publishers with super strength and good alignment
```sql
SELECT hi.hero_name, hi.publisher
FROM hero_information hi
JOIN hero_powers pow ON hi.hero_name = pow.hero_name
WHERE super_strength = TRUE;
```
result
![query 10 image](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Question%203/assets/query10.png)
## Data Set 
We used the superhero Data Set. 
https://www.kaggle.com/claudiodavi/superhero-set/data 
## Evaluation 
This platform provides an efficient system to query data to do analytics on very large data sets such as the one we used. This has many many use cases. 
## Conclusion 
This system can handle queries on very large datasets and return results very fast because of it using MapReduce algorithm in its querying. 
# References 
http://stevekrenzel.com/finding-friends-with-mapreduce 
https://stackoverflow.com/questions/1411199/what-is-a-better-way-to-sort-by-a-5-star-rating

# Contributions 
We Wrote number 1 as a group. 
Nathanael Goertzen did number 2 and made the Video. 
Micheal Homer did question 3. 
Connor Larson Wrote the wiki and compiled all files into one repo. 