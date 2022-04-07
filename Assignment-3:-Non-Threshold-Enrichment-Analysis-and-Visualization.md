# Overall Objective

Perform the non-thresholded gene set enrichment analysis using GSEA on the ranked gene list from last assignment (comes from GSE150392), then visualize it using Cytoscape and the Enrichment Map App, then provide insights on the results.

GSEA:

* Summarized the result
* Compare the result to the thresholded analysis result in A2 qualitatively. (Straight forward comparison or not? Why?)
* Specify versions and cite methods and all resources.

Cytospace & EM:

* Include a screenshot of your network prior to manual layout.
* Number of nodes and edges in the resulting EM? All thresholds used to create this EM?
* Annotate your network and address the parameters used to annotate it. (Even if those are default parameters.)
* Make publication ready graphs.
* Collapse your network to a theme network.
* Major themes present in this analysis? Do they fit with the model? Are there any novel pathways or themes?

Interprations:

* The results support conclusions or mechanism in the original paper? Results differ from the results from A2 thresholded methods?
* Evidence(such as publications) to support some of the results that you see. How?
* Chosen question: Post Analysis

Other:

* Address all questions in the assignment instruction.
* Hand in the .rmd file as well as the knitted .html file.
* Briefly Summarize the previous results.
* Create link to the html notebook on the readme on GitHub.


# Entry 1 - Read and Practice

## Objective

To get prepared before doing the whole assignment.
1. Review course material
2. Read relevant papers
3. Run the example data using Cytoscape, EM and AutoAnnotation

## Time

Mar. 23 - Mar. 29

## Duration

N.A.

## Procedure

* Look at the course slides about GSEA, Cytoscape and the Enrichment Map. 
* Read the [Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap](https://q.utoronto.ca/courses/248455/files/18120902/download?download_frd=1) paper and the [Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles](https://q.utoronto.ca/courses/248455/files/18120909/download?download_frd=1) paper.
* Make sure GSEA, Cytoscape, Enrichment is downloaded and installed properly. Then run the example [Mesenchymal vs Immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk) data downloaded from the Bader Lab.  


## Conclusion & Insights

* Java should be installed prior to the analysis, since GSEA relies on Java very much.
* The nature protocol paper is very informative on the whole process. It teaches you step by step with many useful details. Should always look back to the paper when doing the actual assignment.
* It is not allowed to change the phenotype name in GSEA, you are only allowed to use na_pos and na_neg. Extra labelling might be required when doing the actual analysis.
* Remember to select no_collapse here !! The chip platform should be left blank. This new GSEA version is slightly different from the one used in the paper.
<img width="738" alt="截屏2022-04-07 下午4 20 13" src="https://user-images.githubusercontent.com/29929046/162289373-a5be7d16-6f37-4dbc-8ad8-6a89c1104531.png">

* Once I couldn't find the Enrichment App, but then learned where it is.
<img width="207" alt="截屏2022-04-06 下午3 33 52" src="https://user-images.githubusercontent.com/29929046/162286760-6fa0b715-a3b4-4f06-9e01-92b168f8412e.png">


# Entry 2 - Perform GSEA Analysis

## Objective

Perform the non-thresholded gene set enrichment analysis using GSEA on the ranked gene list from last assignment (comes from GSE150392)

* Summarized the result
* Compare the result to the thresholded analysis result in A2 qualitatively. (Straight forward comparison or not? Why?)
* Specify versions and cite methods and all resources.

Record everything roughly including links in the draft document.

## Time

Mar. 30 - Mar. 31

## Duration

Estimated: 3h
Actual: 3h

## Procedure

* Read the original paper from the [GEO page](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE150392)
* Summarize the data from the last assignment
* Load the up-regulated ranked data (by logFoldChange) together with the gene sets from the Bader Lab containing GO biological process, no IEA and pathways into GSEA. 
* Adjust parameters such as analysis name, max and min gene set size, permutation, output folder, etc. Then click on the run button. 
* Summarize the data, answer the questions according to the objective, and screenshot the figures.
* Record everything in the draft document, including html link to the result and data.


## Conclusion & Insights

* Thought about which criteria should be used to rank. Finally chose logFC since the original paper chose to use logFC.
* The summarizing table was too long to be screenshot. I put the html link into the draft. _(To be figured out)_
* The result can be found on the repo.


# Entry 3 - Perform Cytoscape Analysis

Visualize it using Cytoscape and the Enrichment Map App

* Include a screenshot of your network prior to manual layout.
* Number of nodes and edges in the resulting EM? All thresholds used to create this EM?
* Annotate your network and address the parameters used to annotate it. (Even if those are default parameters.)
* Make publication ready graphs.
* Collapse your network to a theme network.
* Major themes present in this analysis? Do they fit with the model? Are there any novel pathways or themes?

Record everything roughly including links in the draft document.

## Time

Apr. 1 - Apr. 2

## Duration

Estimated: 5h
Actual: 5h

## Procedure




## Conclusion & Insights

* Thought about which criteria should be used to rank. Finally chose logFC since the original paper chose to use logFC.
* The summarizing table was too long to be screenshot. I put the html link into the draft. _(To be figured out)_
* The result can be found on the repo.

# Entry 4 - 

# Entry 5 -