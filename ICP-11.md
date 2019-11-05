# This is my Wiki for ICP 11
# Topic: 
Apache Spark Streaming
# Task
Implement Spark Streaming using a log file generator. Implement Spark Streaming for TCP Socket by writing a spark word count program with Spark Streaming received from a data server listening on a TCP socket.
# Configurations 
Spark and Spark Streaming
# Features: 
Pyspark, Spark Streaming, and Netcat.
[Source code](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%2011)
# Question 1 
Implement Spark Streaming using a log file generator
# Input:  
The first thing I did was put the code into a juypiter notebook so that I would have Pyspark installed. 
I then ran the code from the streaming.py file to start a listener on the log/ directory. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2011/Documentation%20/Screen%20Shot%202019-11-04%20at%206.36.39%20PM.png)
I then started my file.py file in python and ran the code which started generating log files.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2011/Documentation%20/Screen%20Shot%202019-11-04%20at%206.36.50%20PM.png)
# Output:[here](https://github.com/clarson1229/Big-Data-Programing-/tree/master/ICP%2011/Source%20Code/Output)
As the files were created in the log directory my streaming.py file analyzed each file and did a word count on each file and then outputs the result in a text form. I copied all the output and put it into a text file and linked it above. 

# Question 2 
Write a spark word count program with Spark Streaming received from a data server listening on a TCP socket.
# Input:  
First I used Netcat to stream the file on port 9999 which is shown below.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2011/Documentation%20/Screen%20Shot%202019-11-04%20at%206.44.33%20PM.png)
I then translated the scala code to python and ran the code which picked up the stream and did the same word count as above. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%2011/Documentation%20/Screen%20Shot%202019-11-04%20at%206.44.24%20PM.png)
I screenshotted the output in the same picture as the code above. 
# Limitations: 
NONE
# References:
https://github.com/rsanchez-wsu/jfiles/wiki/Windows-10-Telnet-&-NetCat
# Contributions: 
Worked With Micheal Homer and Nathanael Goertzen 