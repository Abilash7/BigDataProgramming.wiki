**# Title:** Lucene and Solr

Solr runs on the Lucene and we run the query inside the Solr and upload the documents.

1.Create the directory and collection in the terminal for Solr:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_SolrCtl.png)

2.Upload the data in the Apache Solr:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_BooksInput.PNG)

3. Once we upload the document into Solr, then we can run queries on the documents like searching for different words.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_BooksOutput.PNG)

4. Performing Boolean NOT query on the books dataset, which requires that the following term not to be present.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_BooleanNOTQuery.PNG)

5. Performing Boolean OR query on the books dataset, which requires either of the terms or both terms to be present in the search query:

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_BooleanORQuery.PNG)

6. Fuzzy Searches:

Solr’s standard query parser supports fuzzy searches based on the Damerau-Levenshtein Distance or Edit Distance algorithm. Fuzzy searches discover terms that are similar to a specified term without necessarily being an exact match. To perform a fuzzy search, use the tilde ~ symbol at the end of a single-word term. For example, to search for a term similar in spelling to "roam," use the fuzzy search:

roam~

This search will match terms like roams, foam, & foams. It will also match the word "roam" itself.

An optional distance parameter specifies the maximum number of edits allowed, between 0 and 2, defaulting to 2. For example:

roam~1

This will match terms like roams & foam - but not foams since it has an edit distance of "2".

For this query to be performed we're editing a movie name in the dataset from "Game of Kings" to "Fame of Kings".

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_FuzzyInput.PNG)

When we search for Game with distance 1, then it returns the output as "Fame of Kings" along with "Game of Thrones" and "Ender's Game".

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_FuzzyOutput.PNG)  

7. Proximity Searches:
A proximity search looks for terms that are within a specific distance from one another.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_ProximityQuery.PNG)

8. Range Searches:

A range search specifies a range of values for a field (a range with an upper bound and a lower bound). The query matches documents whose values for the specified field or fields fall within the range. Range queries can be inclusive or exclusive of the upper and lower bounds. Sorting is done lexicographically, except on numeric fields.

Here in the search, we're using the ID field as the search factor. The search retrieves the movies having the ID from 0380014300 TO 0553573403.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_RangeQuery.PNG)  

9. Now we're using films dataset, we're uploading the document into Solr.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_FilmsDocument.PNG)

10. We are performing a simple search on the films dataset. Searching for a keyword "Park Avenue".

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_FilmsQuery.PNG)

11. We're performing a range query on films dataset. This time instead of using the number range, we're using the word range.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_FilmsRangeWordQuery.PNG)

12. Wildcard Searches:

Solr’s standard query parser supports single and multiple character wildcard searches within single terms. Wildcard characters can be applied to single terms, but not to search phrases.

Here we're searching for Ada*ion, the output result will be the films with the names matching the starting and ending letters in the search query.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_FilmsWildCardQuery.PNG)

13. Wildcard Search using single letter search:

In wildcard search using single letter search, we will be using '?' in the search where the search string te?t would match both test and text.

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_FilmsWildCardQuerySingleLetter.PNG)

14. Wildcard Search using multiple characters search:

In wildcard search using multiple characters search, we will be using '*' in the search where the search: tes* would match test, testing, and tester. 

![](https://github.com/Abilash7/BigDataProgramming/blob/master/ICP6/ICP6_FilmsWildCardQueryMultipleLetters.PNG)

