## **# Title: Big Data Programming Lab Assignment#1**
This is the lab exercise for Big Data Programming course. There are 3 tasks in this lab to be executed.

## Task 1: Implementing a MapReduce algorithm to find mutual friends on Facebook.

For this task, we are taking an adjacency matrix as input. At the initial stage, we are taking a list of person's and their friends list. The friend's list is sent to the record reader and map stage sorts out the friends of two persons at an instance using the principle of one to many in the alphabetical order. In the map output, the two friends are taken as a key and their mutual friends are retrieved as a value pair.
Once the map phase is successfully completed, then in the sorting phase the friends are sorted in the alphabetical order. The output is displayed as an adjacency matrix or the list of friends and their mutual friends in the alphabetical order.

Diagrammatic representation of the MapReduce algorithm implemented and its stages.


