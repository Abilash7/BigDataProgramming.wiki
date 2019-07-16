# **SparkSQL**

Spark	SQL	is	a	relational	query	engine	built	on	top	of	Spark	Core.	Spark	SQL	uses	a	query optimizer	called	Catalyst. Relational	queries	can	be	expressed	using	SQL	or	HiveQL	and	executed	against	JSON, CSV ,	and	various	databases.	Spark	SQL	gives	us	the	full	expressiveness	of	declarative programing	with	Spark	dataframes	on	top	of	functional	programming	with	RDDs.

Task1: Importing a dataset and creating data frames on import.
* Here we are creating a dataframe by name 'ds' and importing/loading the dataset by name 'Survey.csv' into the dataframe.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_CreatingDataFrame.PNG)

* We are printing/showing the dataframe to check if the dataset is loaded properly or not.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_DataFrameShow.PNG)

Task2: Saving the data to a file.

* Here we are saving the data to a file by name 'Survey1.csv' which will be stored in HDFS.

Task3: Checking for duplicate records in the data.
* We are creating a new dataframe by name 'dsdub' and initializing the dataframe with distinct records from the dataframe 'ds'.
* Creating a registerTempTable for each dataframe which registers a DataFrame as a Temporary Table in the SQLContext, upon which we can execute SQL queries on these temporary tables.
* We are creating a new dataframe by name 'minu', on which we are performing SQL query to remove duplicates and show the distinct records.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task1-3.PNG)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task1-3_Output.PNG)

Task4: Apply the Union operation on the dataset and order the output by Country.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task1-4.png)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task1-4OutputUnion.PNG)

Task5: Use GroupBy Query based on treatment.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task1-5.png)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task1-4OutputTreatment.PNG)

Task6: Applying joins and two aggregate functions.

* Here we are performing left join and join operations dsdup and also performing the two aggregate functions SUM and AVG.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task2-1.PNG)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task2-1_Output.PNG)

Task7: Query to fetch the 13th row.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task2-2.PNG)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP3/ICP3_Task2-2_Output.PNG)