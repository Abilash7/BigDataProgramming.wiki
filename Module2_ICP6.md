# **Title: Spark GraphX and Graph Frames part II**

As we have discussed about GraphX features and implementation. Now let us learn about few more algorithms and features related to Graphx.

Task1:Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.
* As we have used trip dataset in the last class, we are using the same dataset here. We are creating a Spark Dataframe and importing few of the required libraries.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP6/Import.PNG?raw=true)

Task2: Triangle Count.
* Computes the number of triangles passing through each vertex.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP6/TriangleCount.PNG?raw=true)

Task3: Shortest Path
* Computes shortest paths to the given set of landmark vertices, where landmarks specify by vertex ID.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP6/ShortestPath.PNG?raw=true)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP6/ShortestPathoutput.PNG?raw=true)

Task4: Page Rank Algorithm

* Identify important vertices in a graph based on connections.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP6/PageRank.PNG)

Task5: Writing to a file.

* Writing results to a parquet file.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP6/WritetoFile.PNG) 

Bonus:

Task1: Apply Label Propagation Algorithm.

Run static Label Propagation Algorithm for detecting communities in networks.

Each node in the network is initially assigned to its own community. At every superstep, nodes send their community affiliation to all neighbors and update their state to the mode community affiliation of incoming messages.

LPA is a standard community detection algorithm for graphs. It is inexpensive computationally, although (1) convergence is not guaranteed and (2) one can end up with trivial solutions (all nodes identify into a single community).

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP6/LabelPropogation.PNG)

Task2: Apply BFS Algorithm.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP6/bfs.PNG?raw=true)
