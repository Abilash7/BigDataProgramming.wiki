**# Title: Sqoop Introduction**
Sqoop is a tool designed to transfer data between Hadoop and relational database servers. It is used to import data from relational databases such as MySQL, Oracle to Hadoop HDFS, and export from the Hadoop file system to relational databases.

**## Why Sqoop?**
Many organizations deploy Hadoop to analyze a vast stream of information. When Big Data storages and analyzers of the Hadoop ecosystem came into the picture. We need some tool to import and export from big data storages to the external world. Here, Sqoop occupies a place in the Hadoop ecosystem to provide feasible interaction between the relational database server and Hadoop’s HDFS

**## Sqoop Features:**
* Allows data imports/exports
* Parallelize data transfer
* Copies data quickly
* Makes data analysis more efficient
* Mitigates excessive loads
In today's class, we're going to perform a few basic operations like import, export, and word count in the hive.

1. Firstly we are logging into the MySQL server in the Cloudera cluster and we are listing the databases and tables available in the Cloudera's MySQL server.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP5/ICP5_Mysql.PNG)

2. Now we are creating a database by name db1 and then we are creating a table with a name acad. Then we are inserting values into the table and performing a select operation to retrieve values from the table to make sure if the values were properly inserted into the table or not.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP5/ICP5_Mysql1.PNG)

3. Sqoop import from RDBMS to HDFS.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP5/ICP5_SqoopImport1PNG.PNG)

As there is not much data to transfer, there only one split on the data and we are specifying only one mapper.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP5/ICP5_SqoopImport2PNG.PNG)

Once the Sqoop import is complete, we need to make sure if the transfer was successful to the target directory. Below is the output image for the reference.
![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP5/ICP5_SqoopImportOurput.PNG)


