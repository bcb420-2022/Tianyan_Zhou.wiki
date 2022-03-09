# Objective
* Use this list of genes:genelist.txt as the query set and run a g:profiler enrichment analysis. 
* Time estimated: 1h
* Time taken: 1h 
* Finished date: 2022-03-08

# Process
1. Go to G profiler[g:profiler ](https://biit.cs.ut.ee/gprofiler/gost)
2. Pasting the gene sets list into the input.
3. The setting: 
* Data sources : Reactome, Go biologoical process, and Wiki pathways
* Multiple hypothesis testing - Benjamini hochberg

# Results
1. What is the top term returned in each data source?
* GO:Biological process: immune system process
* Reactome: Immune System
* Wiki pathways: Allograft Rejection

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
* There are 2020 genes in the immune system process, 2041 genes in the immune system, and 88 genes in allograft rejection

3. How many genes from our query are found in the above genesets?
* There are 409 genes in our query found in the immune system process, 334 genes in our query found in the immune system, and 287 genes in our query found in the allograft rejection.

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
* The number of query genes found does not change. 
* The top Reactome term changes to Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell and the top GO biological process term changes to positive regulation of leukocyte cell-cell adhesion. But, the top term in WP is still allograft rejection. 

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
* immunoreactive subtype


6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

* TFCC is not associated with any pathway or any term.

# Conclusion
* G:profiler is a powerful tool for query set of enrichment analysis.
* NEXT: start assignment 2 