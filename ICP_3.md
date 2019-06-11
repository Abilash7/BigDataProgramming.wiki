## **Lesson 3: Advanced MapReduce Algorithm**

In today's class, we have learned how to implement matrix multiplication algorithm using MapReduce. We're writing a MapReduce java program for implementing matrix multiplication for 2 by 2 matrix. We're using a text file as the input of M, N matrices and using hashmaps for creating the key-value pairs.

Steps to follow:
1. Creating a new project with the name ICP3.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_ProjectStructure.PNG)

2. Under the ICP3 project, we're creating three classes or java programs by the names Map.java, Reduce.java and MatrixMultiplication1.java

Map.java
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_Map.PNG)

Reduce.java
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_Reduce.PNG)

MatrixMultiplication1.java
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_Code.PNG)

3. Exporting the jar file from eclipse to desktop, creating an input text file with M, N matrices and copying the text file into HDFS and creating an output folder. Then importing the jar file into HDFS and execting map and reduce jobs. After successful execution of map and reduce jobs, it creates an output part file.
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_HDFSOutput.PNG)

4. Once we can see the output in HDFS, then we can see the input and output files in the HUE file browser.

Input file:
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_input.PNG)

Output file:
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP3/ICP3_output.PNG)


