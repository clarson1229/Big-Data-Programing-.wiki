# This is my Wiki for ICP 1
# Topic: 
## Installation/Cloudera / Hue
# Task:
## To get Cloudera installed and configured in such a way that we would be able to put data into hadoop and then visualize it with Hue and output some of the lines using HDFS. 
# Configurations:
## Only needed basic configurations in that Cloudera had enough memory and CPU cores to start and run successfully. 
# Features: 
## HUE, HDFS, Hadoop, Cloudera manager. 
# Question 1 
Use the given dataset, Load it in hadoop hdfs
## Input:  
![image](https://user-images.githubusercontent.com/27305718/63532468-5fbd6480-c4d0-11e9-95b3-57b21d0de6ca.png)

## Output:
![image](https://user-images.githubusercontent.com/27305718/63532814-233e3880-c4d1-11e9-8690-bc45f48a6435.png)

# Question 2 
Using the second file, append it to the first file
## Input:  
![image](https://user-images.githubusercontent.com/27305718/63532494-6d72ea00-c4d0-11e9-9ef1-5481103a4ba7.png)

## Output:
Originally the file had 1369 pages but now it has more than that showing that the appending did work. Also the File size went up from 5.3 to 5.4mb 
![image](https://user-images.githubusercontent.com/27305718/63621234-0aa94d80-c5b9-11e9-99a4-0c9dbfa41c50.png)

# Question 3 
Visualize file with Hue
## Input:  
Open HUE from Cloudera Web page
## Output:
![image](https://user-images.githubusercontent.com/27305718/63532534-811e5080-c4d0-11e9-8180-0750cb936494.png)

# Question 4 
View the first and last lines(approximately 5) of merged dataset using appropriate hdfs commands
## Input:  
`hdfs dfs -cat <file path> | (head or tail) -n 5`
## Output:
![image](https://user-images.githubusercontent.com/27305718/63532515-7794e880-c4d0-11e9-9864-b2b347f21fce.png)

# Question 5 
Create a new text file and load it into hdfs and try to append all three datasets.
## Input:  
`VIM thirdDataSet.txt `
![image](https://user-images.githubusercontent.com/27305718/63532569-95fae400-c4d0-11e9-9a7e-5887cb80d543.png)
![image](https://user-images.githubusercontent.com/27305718/63532588-9eebb580-c4d0-11e9-92b2-d54ed87f0a05.png)
![image](https://user-images.githubusercontent.com/27305718/63532604-a612c380-c4d0-11e9-8f62-74d71721ac2e.png)
## Output:
I can see the beginning of the third file and I know that the page length is the same as when I appended the 1st two files So I know it worked. 
![image](https://user-images.githubusercontent.com/27305718/63532623-ad39d180-c4d0-11e9-8b49-a9b67e28e151.png)

## Limitations: 
NONE that I was aware of 
## References:
NONE
## Contributions: 
Worked With and Nathanael Goertzen. In general, we worked on each part separately then got together and checked to see if we were doing the commands the same way and getting the same result. We then went over everything we needed to successfully submit the assignment and made sure we had everything together. 

# Video: 
## https://www.youtube.com/watch?v=UDb22fQDzDs&feature=youtu.be