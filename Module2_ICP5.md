# **Title: Spark GraphX and GraphFrames**

* GraphXis to RDDs as GraphFramesare to DataFrames
* GraphFramesrepresent  graphs:  vertices (e.g.,  users)  and edges  (e.g., relationships  between  users). 
* GraphFramesare based  uponSpark DataFrames
* GraphXare based  upon RDDs

Task1: Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created and concatenate chunks of data.

* We are importing trip dataset and creating a Spark Dataframe named tripdf.
* Registering dataframe into a temporary table, so that we can perform SQL queries on the dataframe.
* We are concatenating the two columns "Start Station" and "End Station"

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_Import%26Concat.PNG)

Task2: Remove Duplicates

* We are performing this using the distinct(), to remove duplicates from the dataframe.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_Dstinct.PNG)

Task3: Name columns

* Here we are naming the columns

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_NameCoulmns.PNG?raw=true) 

Task4: Output dataframe:

* Here the dataframe to a parquet file

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_WriteParquet.PNG?raw=true)

Task5: Create vertices.

* Here we are creating vertices and edges. Vertices takes the default column 'id'. We are aliasing name as id and creating vertices. For edges we are taking Start Station as source and End Station as destination.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_Vertices&edges.PNG?raw=true) 

Task6: Show Vertices.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_ShowVertices.PNG?raw=true)

Task7: Show Edges.

* Here we are showing edges, which contains source and destination.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_ShowEdges.PNG?raw=true)

Task8: Vertex inDegree

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_inDegrees.PNG?raw=true)

Task9: Vertex outDegree

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_outDegrees.PNG?raw=true)

Task10: Apply the motif findings

* Build more complex relationships involving edges and vertices using motifs. The following cell finds the pairs of vertices with edges in both directions between them. The result is a DataFrame, in which the column names are motif keys.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP5/ICP5_find.PNG?raw=true)

