# **Module2-Lab2**

## **Title- Apache Spark**

Apache Spark is an open-source distributed general-purpose cluster-computing framework. Spark provides an interface for programming entire clusters with implicit data parallelism and fault tolerance. Originally developed at the University of California, Berkeley's AMPLab, the Spark codebase was later donated to the Apache Software Foundation, which has maintained it since.

Task1: Finding Facebook common(mutual) friends.

* Importing the required packages.
* Creating a function to map friends to the users
* Removing the friends from the list, who are non mutual in the list.
* Sorting the list and storing it to a variable
* Feeding the input of text file with contents user and his friends.
* Splitting the line into profile and his friends.
* Grouping them by key
task1.py
import os
from pyspark import *

os.environ["SPARK_HOME"] = '/Users/kranthikiranreddy/spark-2.2.0-bin-hadoop2.7'
from operator import add
from pyspark import SparkContext

keys = []


def friendmap(k):
    length=len(k)


    friends = k[1]
    user    = k[0]
    p=[]
    i = str(friends)

    for friend in friends:
            friends.remove(friend)
            p=friends[:]
            key1=sorted([user,friend])
            res=(",".join([str(i)for i in key1]))
            res2=(",".join([str(i)for i in p]))

            keys.append((res,res2))
            friends.append(friend)
    return keys

def mutual(v):
    v=list(v)
    k= ("".join([str(i) for i in v[1]]))
    Q=[]
    M=[]
    P=[]

    mut=k.split(',')
    for i in range(0,len(mut)):
        for j in range(1,len(mut)):
                if mut[i] not in P:
                 if (mut[i]==mut[j]) :

                  M.append(mut[i])
                  Q=M[:]
                  P.append(mut[i])
    return ((v[0],Q))

sc = SparkContext.getOrCreate()
Lines = sc.textFile("file:/Users/kranthikiranreddy/Downloads/facebook_combined.txt")
k=Lines.map(lambda x:(x.split(' ')[0],x.split(' ')[1]))
l=k.groupByKey()

L=[]
k=[]
print(l.take(2))
for x in l.take(30):
    for m in x[1]:
        L.append(m)
    k.append((x[0],L))
    L=[]
prdd=sc.parallelize(k)
qrdd=prdd.map(friendmap)
fqrdd=qrdd.flatMap(lambda x:(x))
rrdd=fqrdd.reduceByKey(lambda x,y:(x+','+y))
mutualfriends=rrdd.map(mutual)
print(mutualfriends.collect())

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/WhatsApp%20Image%202019-07-22%20at%208.46.13%20PM.jpeg?raw=true)

In output we will see list of two friends and their common friends.

Contribution: Logic: Abilash Pandit
Implementation: Kranthi Kiran Reddy & Ugandhar Singhani

Task2: 
a)Create  a  Spark  DataFrame  using  one  of  datasets and try  to  use  all  different StructType.

StructType objects define the schema of Spark DataFrames. StructType objects contain a list of StructField objects that define the name, type, and nullable flag for each column in a DataFrame.
StructType columns are a great way to eliminate order dependencies from Spark code.

* Here we are taking 'WorldCupMatches.csv' dataset and creating a dataframe name StructType schema named mySchema.
* StructType takes list  of StructFields, which has column name of the dataset, datatype and nullable value which is true by default.
* We are creating a Spark dataframe named Structdf and importing 'WorldCupMatches.csv' dataset.
* Dataset contains 19 attributes.
* We are printing the schema, which we have created.
* We are registering the Structdf dataframe so that we can perform SQL queries on the dataframe.
* We are performing basic select to check if the data is loaded correctly or not.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query1.PNG) 

Schema output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Schema.PNG)

Dataframe show Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Show_Output.PNG)

Select Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query1_Output.PNG)

Query2: Here we are performing UnionAll operation on the dataframe, to retrieve the common records between the two dataframes.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query2.PNG) 

UnionAll Output:Records which are common for both the dataframes have been shown.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query2_Output.PNG)

Query3: **Pattern Matching:** One of the widely used features of dataframes is pattern matching. Each pattern match has a set of alternatives, each of them starting with the case keyword. Each alternative has a pattern and expression(s), which will be evaluated if the pattern matches and the percentile symbol % separates pattern(s) from expression(s). The following is an example which demonstrates how to match against a String:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query3.PNG)

Output: We are retrieving Year,City,Home Team Goals from the dataset with pattern matching like Zurich. Below is the output dataframe showing year,city and home team goals for the city Zurich.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query3_Output.PNG)

Query4: **Spark SQL WHERE clause:** As the name suggests, WHERE is used in Spark SQL to filter out records as per the requirement. If you do not want complete data set and just wish to fetch few records which satisfy some condition then you can use WHERE function/operation.
* Here we are retrieving City, Attendance from the dataframe whose attendance is more than 9000 in the descending order

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query4.PNG)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query4_Output.PNG)

Query5: **Left Join:** Queries can access multiple dataframes at once, or access the same dataframe in such a way that multiple rows of the table are being processed at the same time. A query that accesses multiple rows of the same or different tables at one time is called a join query.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query5.PNG)

Output: Here we are joining two dataframes Uniondf and Structdf on city.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query5_Output.PNG)

Query6: **FILTER:** As the name suggests, FILTER is used in Spark SQL to filter out records as per the requirement. If you do not want complete data set and just wish to fetch few records which satisfy some condition then you can use FILTER function/operation.

* Here we are filtering the records whose Half-time home goals are more than 2.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query6.PNG) 

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query6_Output.PNG)

Query7: Spark Dataframe groupBy operation and count.

* Here we are grouping the records by Home Team Goals and counting the records and displaying them.
* We are also performing dropna() operation which removes the records with null values or special characters.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query7.PNG)

Output: Output shows the Home Team Goals and their count.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query7_Output.PNG)

Query8: Spark pattern matching using conditional operator 'and'.

* Here we are selecting the records for Argentina in 1930.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query8.PNG)

Output: Here are the records showing for Argentina in 1930.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query8_Output.PNG)

Query9: **Drop:** Drop operation drop the specified columns.

* Here we are performing drop operation on the dataframe to drop the columns "Home Team Name" and "City" as those columns have null values and special characters in the data cells.

Output: Dataframe showing the records with "Home Team Goals" and "City" columns dropped.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query9_Output.PNG)

Query10: **withColumnRenamed:** withColumnRenamed renames an existing column in a DataFrame and returns a new DataFrame.

Below are the parameters for withColumnRenamed.
* df: Any SparkR DataFrame
* existingColName: String, name of column in DataFrame
* newColName: String, new column name
* Here we are renaming multiple column's in the dataset as there are many columns with spaces in them.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query10.PNG)

Query11: **PartitionBy:** Spark SQL is able to generate partitions dynamically at the file storage level to provide partition columns for tables.

Spark SQL discovers the partitions and registers them in the Hive metastore.

* Here we are writing dfquery10 dataframe into parquet file format and creating partitions based on "Year" and we are using 'gzip' compression technique.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query11.PNG)

Output: The above operation creates partitions, which create parquet files year wise and a deafult hive partition.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query11_Output.PNG)

RddQuery1: At a high level, every Spark application consists of a driver program that runs the user’s main function and executes various parallel operations on a cluster. The main abstraction Spark provides is a resilient distributed dataset (RDD), which is a collection of elements partitioned across the nodes of the cluster that can be operated on in parallel. RDDs are created by starting with a file in the Hadoop file system (or any other Hadoop-supported file system), or an existing Scala collection in the driver program, and transforming it. Users may also ask Spark to persist an RDD in memory, allowing it to be reused efficiently across parallel operations. Finally, RDDs automatically recover from node failures.
take() action: which takes n as a parameter.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_RDD1.PNG)

RddQuery2: filter: Return a new dataset formed by selecting those elements of the source on which func returns true.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_RDD2.PNG)

RddQuery3: flatMap: Similar to map, but each input item can be mapped to 0 or more output items (so func should return a Seq rather than a single item). 

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_RDD3.PNG)

RddQuery4: filtering the lines by Final and counting them, which means number of times Final was played.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_RDD4.PNG) 

RddQuery5: filtering the lines and retrieving the records whose attendance is greater than 4444.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_RDD5.PNG)

Contribution: Queries implementation: Abilash Pandit & Kranthi Kiran Reddy
Research and query ideas: Ugandhar Singhani

Task3: Perform Word-Count on Twitter Streaming Data using Spark.

Twitter offers two APIs.One search API that essentially allows us to retrieve tweets based on search terms. Twitter offers a live streaming API which allows to ingest tweets as they are emitted in the blogosphere.
* Here we are creating a Twitter developer account to get authorize the twitter data.
* On successful account creating we will receive Access token, access secret, consumer key and consumer secret key to authorize the Twitter data.
* Creating a Twitter listener class and specifying the keyword or hashtag 'sony', which retrieves the tweets containing #sony by creating a TCP socket by running _netcat_, a small utility found in most systems,as a data server with the command> nc -lk 9999(port number).
* In the spark part we are creating a Streaming Context to stream the twitter data and mentioning 300s as buffer time by creating a checkpoint to allow RDD recovery.
* Writing the logic for word count.
* Mentioning the awaitTermination function, so that the user can terminate the streaming word count process whenever required.

Below image shows a tweet with sony keyword.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Streaming.png)

Output: Word count output.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Streaming-output.png)

Task4: **Spark Graphx**
Graph processing is an important aspect of analysis that applies to a lot of use cases. Fundamentally graph theory and processing are about defining relationships between different nodes and edges. Nodes or vertices are the units while edges define the relationships between nodes. This works great for social network analysis and running algorithms like PageRank to better understand and weigh relationships.

Some business use cases include looking at central people in social networks (identifying who is most popular in a group of friends), ranking the importance of papers in bibliographic networks (which papers are most referenced), and of course ranking web pages.

This Bay Area bike share data used in this example is free for use by the public on the website linked above. The way you’re going to orient your analysis is by making every vertex a station and each trip an edge connecting two stations. This creates a directed graph.

* Here we are creating a spark dataframe by importing 'wordgame_20170721.csv' dataset.
* Creating edges and vertices from the dataframe.
* Creating a graph of edges and vertices.
**Page Rank Algorithm:**
PageRank is a link analysis algorithm and it assigns a numerical weighting to each element of a hyperlinked set of documents, such as the World Wide Web, with the purpose of "measuring" its relative importance within the set. The algorithm may be applied to any collection of entities with reciprocal quotations and references. The numerical weight that it assigns to any given element E is referred to as the PageRank of E and denoted by {\displaystyle PR(E).} PR(E).

A PageRank results from a mathematical algorithm based on the webgraph, created by all World Wide Web pages as nodes and hyperlinks as edges.

* Here we are performing page rank on 'id', which retrieves the ids and their ranks(probability among all the ids).
* For each iteration the Probability is updated.

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/WhatsApp%20Image%202019-07-22%20at%2010.19.16%20PM.jpeg?raw=true)

B) As we could see in the output the word "fat" has highest probability of 17.059, which means author used that word with more frequency.

Contribution: Implementation: Ugandhar Singhani
Logic(analyzing and deciding vertices and edges): Kranthi Kiran Reddy & Abilash Pandit

