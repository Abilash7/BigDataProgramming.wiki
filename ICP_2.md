## **Lesson 2: Hadoop Distributed File System, MapReduce, and BigData Applications**

In this lesson, we are going to discuss Hadoop MapReduce and Hadoop Distributed File System (HDFS) problem statement: 1. Counting the frequency of words in the given input with MapReduce algorithm: Using the wordcount doing the odd-even count in Cloudera eclipse.

Steps to follow:
1. You can use your own IDE. Here I used Eclipse Luna which is already there in Cloudera Hadoop distribution.
2. Open Eclipse--> Click on New--> Java Project--> Name the project--> click finish. Here I'm creating a project by name BigDataProgramming, under that I'm creating a subdirectory by name ICP2, under that I'm creating 3 java programs by name WordCount.java, NumberCount.java, and CharFreq.java. Then we need to import the required packages.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_FolderStructure.PNG)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_WordCount.PNG)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_NumberCount.PNG)

3. Then we need to export the jar files from Eclipse to local and we need to copy the relevant text input files to HDFS

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_Export.PNG)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_JarExport.PNG)

4. After successful execution of map and reduce jobs, output files are created in the relevant directories in HDFS.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_HDFSOutput.PNG)

5. Viewing the input and output files in the HUE file browser

WordCount Hue Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_HUEWordCountOutput.PNG)

NumberCount HUE Output:
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_HUENumberCountOutput.PNG)

CharFreq HUE Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP2/ICP2_HUEOutput.PNG)


