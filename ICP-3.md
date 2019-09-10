# This is my Wiki for ICP 3
# Topic: 
Hadoop Distributed File System (HDFS)/ MapReduce and Big Data Applications
# Task
To Create a Map-Reduce Program to perform the task of matrix multiplication.
# Configurations 
No Special configurations. Just need Cloudera VM with Hadoop installed and running.  
# Features: 
Hadoop MapReduce and HDFS
# Question 1 
# Input:  
<img width="408" alt="Screen Shot 2019-09-09 at 9 15 50 PM" src="https://user-images.githubusercontent.com/27305718/64579645-36faf300-d349-11e9-9baf-e554daa19f57.png">
<img width="421" alt="Screen Shot 2019-09-09 at 9 16 10 PM" src="https://user-images.githubusercontent.com/27305718/64579646-36faf300-d349-11e9-8270-0b44e00ec5a0.png">

I took the above input files from the given reference and then put them into Hadoop using
` hadoop fs -put file0 /user/cloudera/ICP3/input `

Then I built my java file using these commands 
![image](https://user-images.githubusercontent.com/27305718/64580009-7118c480-d34a-11e9-946d-34297b56fa56.png)
And finally I ran the following command to execute the job 

` hadoop jar wordcount.jar WordCount /user/cloudera/ICP3/input /user/cloudera/ICP3/output `

After it executed I was left with the following output below. 

# Output:
<img width="459" alt="Screen Shot 2019-09-09 at 8 35 44 PM" src="https://user-images.githubusercontent.com/27305718/64579644-36625c80-d349-11e9-9c32-8a17fc82eb37.png"> 

# Limitations: 
None that I am aware of. 
# References:
- http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/9-parallel/matrix-mult.html
- https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/
- https://github.com/chenmiao/Big_Data_Analytics_Web_Text/wiki/Hadoop-with-Cloudera-VM-(the-Word-Count-Example)

# Contributions: 
Worked With Micheal Homer and Nathanael Goertzen 