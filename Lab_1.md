## **# Title: Big Data Programming Lab Assignment#1**
This is the lab exercise for Big Data Programming course. There are 3 tasks in this lab to be executed.

## Task 1: Implementing a MapReduce algorithm to find mutual friends on Facebook.

For this task, we are taking an adjacency matrix as input. At the initial stage, we are taking a list of person's and their friends list. The friend's list is sent to the record reader and map stage sorts out the friends of two persons at an instance using the principle of one to many in the alphabetical order. In the map output, the two friends are taken as a key and their mutual friends are retrieved as a value pair.
Once the map phase is successfully completed, then in the sorting phase the friends are sorted in the alphabetical order. The output is displayed as an adjacency matrix or the list of friends and their mutual friends in the alphabetical order.

Diagrammatic representation of the MapReduce algorithm implemented and its stages.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task1/Lab1_MapReduceDiagram.png)

We are using a jar file and feeding it to Hadoop:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task1/Hadoop%20jar%20task%201.PNG)

Output file:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task1/Task%201%20output%202.PNG)

Contributions for Task1:
Logic: Abilash Pandit
Implementation: Kranthi Kiran Reddy and Ugandhar Sonu Singhani

## Task2: Counting and Summing
In this task, we are giving two text files as input. We are creating the separate java files for Map, Reduce and Decrease. We are exporting a jar file into the local and putting the two input files into HDFS. Then we are feeding the jar to Hadoop. For this task, we have implemented the algorithm similar to the word count frequency, we are taking the input from the multiple files and writing the output into the multiple files. MapReduce job gives two output files which contain a list of the words and their frequency or count.

Task3: HIVE Usecase.

For this task, we have chosen the Super Heroes Dataset which was provided. There are two CSV files in the dataset directory. We have created two tables by name heroinfo and heropowers table and joining them.



![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Create%20table.PNG)

**Query1:**



