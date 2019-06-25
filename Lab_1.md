## **# Title: Big Data Programming Lab Assignment#1**
This is the lab exercise for Big Data Programming course. There are 3 tasks in this lab to be executed.

## Task 1: Implementing a MapReduce algorithm to find mutual friends on Facebook.

For this task, we are taking an adjacency matrix as input. At the initial stage, we are taking a list of person's and their friends list. The friend's list is sent to the record reader and map stage sorts out the friends of two persons at an instance using the principle of one to many in the alphabetical order. In the map output, the two friends are taken as a key and their mutual friends are retrieved as a value pair.
Once the map phase is successfully completed, then in the sorting phase the friends are sorted in the alphabetical order. The output is displayed as an adjacency matrix or the list of friends and their mutual friends in the alphabetical order.

Diagrammatic representation of the MapReduce algorithm implemented and its stages.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task1/Lab1_MapReduceDiagram.png)

We are using a jar file and feeding it to Hadoop:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task1/Hadoop%20jar%20task%201.PNG)

Output file:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task1/Task%201%20output%202.PNG)

Contributions for Task1:
Logic: Abilash Pandit
Implementation: Kranthi Kiran Reddy and Ugandhar Sonu Singhani

## Task2: Counting and Summing
In this task, we are giving two text files as input. We are creating the separate java files for Map, Reduce and Decrease. We are exporting a jar file into the local and putting the two input files into HDFS. Then we are feeding the jar to Hadoop. For this task, we have implemented the algorithm similar to the word count frequency, we are taking the input from the multiple files and writing the output into the multiple files. MapReduce job gives two output files which contain a list of the words and their frequency or count.

Task3: HIVE Usecase.

For this task, we have chosen the Super Heroes Dataset which was provided. There are two CSV files in the dataset directory. We have created two tables by name heroinfo and heropowers table and joining them.

Creating table heropowers:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Create%20table.PNG)

**Query1:**

Task3: Solr

For this task, we have chosen heroes_information.csv from the same superhero dataset. 
Here we have created a collection by name superheroes2 and edited the schema and added the dynamic fields which are required.

Creating a Solr superheroes2 collection:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrCollectionCreation.PNG)

Editing the schema and adding the dynamic fields:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrSchemaUpdate.PNG)

Uploading the document on Apache Solr cluster:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SoleDocumentUpload.PNG)

Query1: Basic Search

In the query we are searching for a keyword "Batman", the output displayed will the row containing the keyword or superhero name Batman.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrBasicSearch.PNG) 

Query2: NestedQuery: Boolean +

In this query, we are using the boolean operator +, which requires both the terms in the search query to be present in the file.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrBoolean%2BQuery.PNG)

Query3: NestedQuery: Boolean AND

Requires both terms on either side of the Boolean operator to be present for a match.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrBooleanANDQuery.PNG)

Query4: NestedQuery: Boolean OR

Requires that either term (or both terms) be present for a match.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrBooleanORQuery.PNG)

Query5: NestedQuery: Boolean NOT

Requires that either term (or both terms) be present for a match.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrBooleanNOTQuery.PNG)

Query6: NestedQuery: ConstantScoreBoost with ^

Constant score queries are created with <query_clause>^=<score>, which sets the entire clause to the specified score for any documents matching that clause. This is desirable when you only care about matches for a particular clause and don’t want other relevancy factors such as term frequency (the number of times the term appears in the field) or inverse document frequency (a measure across the whole index for how rare a term is in a field).

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrConstantBoostQuery.PNG)

Query7: Fuzzy Search

Solr’s standard query parser supports fuzzy searches based on the Damerau-Levenshtein Distance or Edit Distance algorithm. Fuzzy searches discover terms that are similar to a specified term without necessarily being an exact match. To perform a fuzzy search, use the tilde ~ symbol at the end of a single-word term. For example, to search for a term similar in spelling to "roam," use the fuzzy search

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrFuzzySearch1.PNG)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrFuzzySearch2.PNG)

Query8: Proximity Search

A proximity search looks for terms that are within a specific distance from one another.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrProximityQuery1.PNG)

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrProximityQuery2.PNG)

Query9: WildCardMultipleCharacter 

The wildcard search: tes* would match test, testing, and tester. You can also use wildcard characters in the middle of a term. For example: te*t would match test and text. *est would match pest and test.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrWildCardMultipleCharacterQuery.PNG)

Query10: NumberRangeQuery

A range search specifies a range of values for a field (a range with an upper bound and a lower bound). The query matches documents whose values for the specified field or fields fall within the range. Range queries can be inclusive or exclusive of the upper and lower bounds. Sorting is done lexicographically, except on numeric fields. 

![](https://github.com/Abilash7/BigDataProgramming/blob/master/Lab1/Task3/Solr/Lab1_SolrNumberRangeQuery.PNG)









