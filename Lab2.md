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

Query6: **FILTER:** As the name suggests, WHERE is used in Spark SQL to filter out records as per the requirement. If you do not want complete data set and just wish to fetch few records which satisfy some condition then you can use WHERE function/operation.

* Here we are filtering the records whose Half-time home goals are more than 2.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query6.PNG) 

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query6_Output.PNG)

Query7: Spark Dataframe groupBy operation and count.

* Here we are grouping the records by Home Team Goals and counting the records and displaying them.
* We are also performing dropna() operation which removes the records with null values or special characters.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab2/Task2/Lab2_Task2_Query7.PNG)
