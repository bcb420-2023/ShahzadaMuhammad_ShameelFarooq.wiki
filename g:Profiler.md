# Objective

Complete homework assignment. Use g:profiler


# Duration

Time estimated: 1 hour

Time Taken: 1.5 hours

# Answers

**1. What is the top term returned in each data source?**

GO:BP -> Immune system process

REAC -> Immune system

WP -> TYROBP causal network in microglia

**2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**

GO:BP -> Immune system process -> 2683

REAC -> Immune system -> 2041

WP -> TYROBP causal network in microglia -> 60

**3. How many genes from our query are found in the above genesets?**

GO:BP -> Immune system process -> 287

REAC -> Immune system -> 217

WP -> TYROBP causal network in microglia -> 27


**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

Yes, it changed the results. The top term for the GO:BP and REAC changed.


**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

Most probably the immunoreactive subtype.


**6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

Nope, it's not found. 