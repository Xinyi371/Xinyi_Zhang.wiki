_(This s a migrated and revised journal.)_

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

## Objective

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

1. Open the Cytoscape and the Enrichment Map, load the GSEA result data from last step. 
2. Adjust the parameters, such as FDR q-value, p-value, metric, edge similarity value and NES and record it. 
3. Select all nodes and record the number, then deselect the nodes and select all edges, and record the number. 
4. Download and open the AutoAnnotate application of Cytoscape, use the default parameters to annotate the map and record it. 
5. Use the AutoAnnotation to collapse the view for a publication ready figure and screenshot it.


## Conclusion & Insights

* Do not put multiple folders in the GSEA result folder, otherwise the Cytoscape will not be able to identify which one to use.
* To get the number of edges and nodes, use select nodes(edges) and unselect nodes(edges) function on the menu bar.

<img width="609" alt="截屏2022-04-07 下午4 46 06" src="https://user-images.githubusercontent.com/29929046/162297175-a752740a-3db1-4c03-afed-9c878b38e1de.png">

* Have to download the AutoAnnotation prior to the annotation.
* The Cytoscape crashed several times and sometimes it shows double on the annotation. Closed the whole app and redo for several times. The result will be slightly different every time. 
* Save the result or at least screenshot every time so that when it crashes or show doubles, you can always find the previous result.
* Do not pay too much attention on this. It will be used mainly when preparing the publication ready figure to make the label clear.

<img width="237" alt="annotation parameters" src="https://user-images.githubusercontent.com/29929046/162294070-e67977f5-ff09-4723-8690-e02a4ccc4b0c.png">


* 1/2 will be a good scale when collapsing.

<img width="268" alt="截屏2022-04-07 下午4 48 02" src="https://user-images.githubusercontent.com/29929046/162298111-d5661777-f575-41b7-9fe0-d3e85149c82d.png">


# Entry 4 - Organizing

## Objective

Make and initial submission.
Organize all works on Rmarkdown and knit it to html.
* Add figures, legends and tables
* Organize words
* Add bibliography

## Time

Apr. 3 - Apr. 4

## Duration

Estimated: 1h
Actual: 1.5h

## Procedure

1. Using Rmarkdown to organize works (answers, tables, figures, legends, etc.)
2. Add bibliography using bibtex from google scholar and knit the Rmarkdown file to html. 
3. Submit html, rmd, bib and the folder.

## Conclusion & Insights

* Have to use the Bibtex for the assignment: 
> Go to google scholar, search for the article, click on the "cite", choose bibtex, then copy and paste. 
> Create a new file in R studio and change the extension to .bib.
> Add the name of the .bib to the top like this (example according to rmd file on the repo)
* Photoshoped the long table graph to a long graph.

# Entry 5 - Revise the Work

## Objective

Fix problems.

## Time

Apr 6.

## Duration

Estimated: 2h
Actual: 3h

## Procedure

1. Added legends
2. Revised citation. Added csl.

## Conclusion & Insights

* A legend is different from a title!
* You have to download the matching .csl file (The whole folder has been pulled and saved in BCB420 folder on desktop), and add the csl on Rmarkdown.
* Add link-citations: yes on the top to link citations.

<img width="327" alt="截屏2022-04-07 下午7 03 09" src="https://user-images.githubusercontent.com/29929046/162333324-89a04b1e-87aa-432a-a77d-cc594d45202c.png">

* YOU HAVE TO ADD IN-TEXT CITATION PROPERLY TO MAKE IT WORK

<img width="518" alt="截屏2022-04-07 下午7 04 41" src="https://user-images.githubusercontent.com/29929046/162333482-918a15f0-8076-4344-95c1-51a585059d94.png">

BibDesk: A useful tool

<img width="802" alt="截屏2022-04-07 下午9 22 59" src="https://user-images.githubusercontent.com/29929046/162344854-5b24c8fb-5cdf-47e7-a78d-7addaea8d5c0.png">


# Other Insights After the Assignment

* Should have used log_10(p-Value)*sin(FC) instead of logFC to rank for a more accurate result.
* The enrichment result in the Virus group is much larger than that in the Mock group. Might be caused by not well completed data procession.


# Reference

1. Sharma A, Garcia Jr G, Wang Y, Plummer JT, Morizono K, Arumugaswami V, et al. Human iPSC-derived cardiomyocytes are susceptible to sars-cov-2 infection. Cell Reports Medicine. 2020;1:100052.

2. Xie Y. Knitr: A comprehensive tool for reproducible research in r. Implement Reprod Res. 2014;1:20.

3. James DA, Falcon S. RSQLite: SQLite interface for r. R package version 011. 2011;1.

4. Reimand J, Isserlin R, Voisin V, Kucera M, Tannus-Lopes C, Rostamianfar A, et al. Pathway enrichment analysis and visualization of omics data using g: Profiler, gsea, cytoscape and enrichmentmap. Nature protocols. 2019;14:482–517.

5. Merico D, Isserlin R, Stueker O, Emili A, Bader GD. Enrichment map: A network-based method for gene-set enrichment visualization and interpretation. PloS one. 2010;5:e13984.

6. Subramanian A, Tamayo P, Mootha VK, Mukherjee S, Ebert BL, Gillette MA, et al. Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences. 2005;102:15545–50.

7. Mootha VK, Lindgren CM, Eriksson K-F, Subramanian A, Sihag S, Lehar J, et al. PGC-1α-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes. Nature genetics. 2003;34:267–73.

8. Liberzon A, Subramanian A, Pinchback R, Thorvaldsdóttir H, Tamayo P, Mesirov JP. Molecular signatures database (msigdb) 3.0. Bioinformatics. 2011;27:1739–40.

9. Liberzon A, Birger C, Thorvaldsdóttir H, Ghandi M, Mesirov JP, Tamayo P. The molecular signatures database hallmark gene set collection. Cell systems. 2015;1:417–25.

10. Shannon P, Markiel A, Ozier O, Baliga NS, Wang JT, Ramage D, et al. Cytoscape: A software environment for integrated models of biomolecular interaction networks. Genome research. 2003;13:2498–504.

11. Kumar S, Curran JE, Kumar K, DeLeon E, Leandro AC, Peralta J, et al. Disease modeling and disease gene discovery in cardiomyopathies: A molecular study of induced pluripotent stem cell generated cardiomyocytes. International journal of molecular sciences. 2021;22:3311.

12. Perez-Bermejo JA, Kang S, Rockwood SJ, Simoneau CR, Joy DA, Silva AC, et al. SARS-cov-2 infection of human iPSC–derived cardiac cells reflects cytopathic features in hearts of patients with covid-19. Science translational medicine. 2021;13:eabf7872.

13. Filatov V, Katrukha A, Bulargina T, Gusev N. Troponin: Structure, properties, and mechanism of functioning. Biochemistry c/c of Biokhimiia. 1999;64:969–85.

