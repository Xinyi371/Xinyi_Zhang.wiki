# Objective

* Perform a gene list enrichment analysis with given query set and parameters using G:Profiler.
* Learn to use threshold gene enrichment analysis tool on the fly.

# Duration

Time estimated: 1 hour

Time taken: 1.5 hours

# Procedure

1. Use the given gene list as input to run G:Profiler
2. Select "GO biologoical process" for GO; select "Reactome" and "WikiPathways" for data source.
3. Set Benjamini-Hochberg as significance threshold.

# Result
## What is the top term returned in each data source?

GO biological process: Immune system process Reactome: Immune System WikiPathways: TYROBP causal network in microglia.

## How many genes are in each of the above genesets returned?

Immune system process (GO biological process): 2748 Immune System (Reactome): 2041 TYROBP causal network in microglia (WikiPathways): 63

## How many genes from our query are found in the above genesets?

GO biological processes: 287 Reactome: 218 WikiPathways: 27

## Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes, it did.

# Conclusion

## Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Immunoreactive, differentiated, mesenchymal, and proliferative.