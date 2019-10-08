# This is my Wiki for ICP 7
# Topic: 
Independent Column based No SQL Tool -Cassandra
# Task
Install Cassandra Create a keyspace and table based on the given dataset. Then to make queries on that table.
# Configurations 
Cassandra installation. python 2.7 and java JDK 8 
# Features: 
Cassandra 
# Setup 
The first thing to do was to create the keyspace for Cassandra. Then to show that it was created. The last thing to do was to create the actual table. We used the values from the cvs header to get the column names.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%207/Documentation/Screen%20Shot%202019-10-07%20at%206.57.06%20PM.png)
We Then loaded the data from the employee_entries.csv file with appropriate header names. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%207/Documentation/Screen%20Shot%202019-10-07%20at%206.58.30%20PM.png)
Then was to show that the table was loaded with data with a select all query.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%207/Documentation/Screen%20Shot%202019-10-07%20at%206.59.03%20PM.png)


# Queries 
1. List the empID, ename, jobtitle, and hiredate of employee from the employee table.
For this one, we selected the employee_id, department, job title and last name from the table. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%207/Documentation/Screen%20Shot%202019-10-07%20at%207.00.56%20PM.png)
2. List the name, salary of the employees who are clerks.
For this one, we Selected the name and salary where jobtitle = clerk.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%207/Documentation/Screen%20Shot%202019-10-07%20at%207.07.05%20PM.png)
3. List the name, job, salary of every employee joined on ‘February, 18, 2000’.
For this one we selected name, jobtitle, and salary where hiredate = 2000-2-18.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%207/Documentation/Screen%20Shot%202019-10-07%20at%207.08.09%20PM.png)
4. List the name and annual salary of all the employees.
For this one, we selected the name and salary for all employees. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%207/Documentation/Screen%20Shot%202019-10-07%20at%207.09.00%20PM.png)
5. Display employees’ names, salary and manager values of those employees whose salary is 45000 from employee table using SELECT statement.
For this one we selected Name, salary, and manager Id where salary = 4500.
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/ICP%207/Documentation/Screen%20Shot%202019-10-07%20at%207.11.36%20PM.png)

# Limitations: 
NONE
# References:
https://umkc.app.box.com/s/7m961hd78kovsgcjhkaap0xggzkrib0i
# Contributions: 
Worked With Micheal Homer and Nathanael Goertzen 