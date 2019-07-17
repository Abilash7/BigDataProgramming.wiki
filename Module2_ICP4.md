# **Spark Streaming**

Spark Streaming is used to stream real-time data from various sources like Twitter, Stock Market, and Geographical Systems and perform powerful analytics to help business.

Task1: Spark Streaming using the log file generator.

* Creating log files using the python file generator code, where we are providing 'hobbit.txt' as input to the python code.
* Then we are creating a directory named 'log' and storing the log files into that directory.

* We are providing 5sec sleep time so that each log file will be created with a time gap of 5sec.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP4/ICP4_Task1_GeneratorCode.PNG) 

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP4/ICP4_Task1_Generator.PNG)

Spark Streaming:

* In the below code we are providing logic for spark word count, which uses streaming as input from the log files generated.
* In the end, we are providing an awaitTermination() function which awaits users to terminate the streaming.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP4/ICP4_Task1_SparkStreaming.PNG)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP4/ICP4_Task1_Output.PNG)

Task2: Spark wordcount program of Spark Streaming received from a data server listening on a TCP socket.

* Here we are creating an RDD for socket text stream using the hostname and port number from which we are giving the input stream to the code task2.py.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP4/ICP4_Task2_Code.PNG)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP4/ICP4_Task2_InputStream.PNG)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP4/ICP4_Task2_Output.PNG)



