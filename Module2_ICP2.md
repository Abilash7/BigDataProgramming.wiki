# **Title: Implementing Searching and Sorting algorithms using Apache Spark**

Task1: Merge Sort Algorithm
Merge Sort is a Divide and Conquer algorithm. It divides input array into two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is a key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.

Code:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP2/ICP2_Task1_Code.PNG)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP2/ICP2_Task1_Output.PNG)

**Summary:**

* Defining a function merge and passing left, right as arguments.
* Comparing the lengths of the right and left and appending the element if the length of the left is less than right, else appending the element to the right.
* Swapping the elements by comparing them.
* Defining a spark context.
* Parallelizing the list of numbers.
* Applying map transformation using merge sort on the list.
* Printing the elements in the sorted order.
Task2: Implement Breadth First Search in Graph in Apache Spark

Code:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP2/ICP2_Task2_Code.PNG)

Output:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Module2/ICP2/ICP2_Task2_Output.PNG)

**Summary:**

* Defining a function BFS and passing graph.
* Traversing through each node.
* Printing the root node
* If the node is visited, then the appended to the queue.
* Defining the function visit and printing the nodes.
* Defining the spark context and taking a list of nodes and mentioning the adjacent node to each node and parallelizing them.
* Using a map transformation BFS and printing the traversed vertices or nodes.