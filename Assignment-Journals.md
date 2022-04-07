# **Account Setup**

## 1.1 Objective
To set up things we need for the course.

## 1.2 Estimated duration
Estimated: 1h

Started: 18-01-22, 4:30 EST

Finished: 18-01-22, 5:30 EST

## 1.3 Results and Data
Student repository and student wiki has been set up on github and links have been added to the main page. Docker has been installed successfully.

## 1.4 Conclusions
Account Set up has been finished.

# **Cleaning Dataset**

## 2.1 Objective
The major objective of this assignment was to identify the best dataset that meet the all stated requirements: (1) Be a (bulk) RNA-seq experiment (not microarray or single cell RNA-seq) that was run on human cells, (2) Contain the processed raw data available as counts, (3) Have a publication associated with it Have complete coverage, and (4) Be of high quality (i.e. contain many replicates, was conducted on mature platforms, and is fairly recent)
The selected dataset is extracted from the publication entitled “Alveolitis in severe SARS-CoV-2 pneumonia is driven by self-sustaining circuits between infected alveolar macrophages and T cells, with GSE code of GSE155249”

## 2.2 Duration
Estimated: 5h Actual: 15h

## 2.3 Description of Data
They compared BAL samples from 86 patients with respiratory failure caused by severe SARS-CoV-2 pneumonia to BAL specimens from 252 patients with pneumonia caused by other infections and intubated patients without pneumonia, which were collected prospectively before and throughout the pandemic. They got samples from numerous patients within 48 hours of intubation and sequentially throughout their illness, which allowed us to learn more about the early aetiology of COVID-19-induced acute respiratory distress syndrome (ARDS). Multicolor flow cytometry was used to identify CD4+ and CD8+ T cells, monocytes, mature and immature alveolar macrophages, and neutrophils in BAL samples. In a subset of patients with confirmed COVID-19, we also did bulk transcriptome profiling of flow cytometry-sorted alveolar macrophages. In addition, they used single cell RNA-Seq on BAL fluid from 5 patients with severe SARS-CoV-2 pneumonia who were intubated less than 48 hours after infection.

## 2.4 Procedure
### 2.4.1 Setup
Firstly, I have loaded required packages that are; “BiocManager (required for loading another package related to data)”, “GEOmetadb (for downloading data)”, “tidyverse (for data cleaning and visualization)”, “knitr (for setting options in rmarkdown)”, “sjPlot (for making tables in rmarkdown)”, and “reshape2 (for converting wide data to long format).
### 2.4.2 Finding Dataset
For finding dataset, I have used the “dbconnect”, and “dbgetquery” function, and selected the data GSE code of GSE155249.
### 2.4.3 Loading Data
The dataset is downloaded and loaded by “get_raw (a function that downloads data, only if necessary), that function is made and given in html”.
### 2.4.4 Cleaning
For cleaning dataset, missing values are checked, and removed. The duplicated genes IDs are searched and not find any duplicates. After that outlier are identified using boxplots and removed.
### 2.4.5 Normalizing
The normalization is checked by plotting the histograms and found that the some of the variables are not following normal distribution, and have skewed distribution, that’s why “logarithm” is used to make them normal.

## 2.5 Results
Overall, the dataset was pretty fine, as there were no missing values in the data, and no genes were duplicated, but the boxplots shows that there were some outliers in the data for variable “Number of SARS – Covid Cases”, and these were removed using boxplots, as first, I have identified the outliers then removed by filtering them. Before normalizing, I have plotted the results through histograms, and found the variables as skewed, that’s why I used “log”to make them approximately normal.

## 2.6 Conclusion
The assessment provides a great chance of learning to work in R friendly environment, as I have done R – Coding, and formatted tables within R. Additionally, I have learned how to clean, normalize, and process the data using R, and the best thing I have learned is visualization of data through boxplots, and histogram. In future, I will try to extend the analysis using advanced tools in R.

## 2.7 References
[1] Grant, R. A., Morales-Nebreda, L., Markov, N. S., Swaminathan, S., Guzman, E. R., Abbott, D. A., ... & NU SCRIPT Study Investigators. (2020). Alveolitis in severe SARS-CoV-2 pneumonia is driven by self-sustaining circuits between infected alveolar macrophages and T cells. bioRxiv.
[2] Zhu, Y., Davis, S., Stephens, R., Meltzer, P. S., & Chen, Y. (2008). GEOmetadb: powerful alternative search engine for the Gene Expression Omnibus. Bioinformatics, 24(23), 2798-2800.
[3] Wickham, H., & Wickham, M. H. (2017). Package tidyverse. Easily Install and Load the ‘Tidyverse.

#  Differential Exression

## 3.1 Objective
The major objective of this Assignment is to find the differentially expressed genes from following study. 
The dataset we selected is from this publication: Sharma A, Garcia G Jr, Wang Y, Plummer JT et al. Human iPSC-Derived Cardiomyocytes Are Susceptible to SARS-CoV-2 Infection. Cell Rep Med 2020 Jul 21;1(4):100052. PMID: 32835305. The data used for this assignment is the normalized count matrix from assignment #1.

## 3.2 Duration

Estimated: 7h
Actual: 8h

## 3.3 Procedure
### 3.3.1 Identifying DEGs
edgeR was used to identifying DEGs from the normalized count matrix. Since this study only contains two groups, so the design matrix for edgeR is simple, i.e., controls vs. treatments. glmQLFit function was used for fitting the model for finding DEGs. Two cutoffs were used for DEGs, FDR<0.05 with abs(logFC)>2. 
### 3.3.2 DEG visualization
After we obtained the DEGs, ggplot2 was used to generate a volcano plot for DEGs. In the volcano plot, up and down regulated genes were colored with red and green, respectively. 
### 3.3.3 Heatmap of DEGs
gplots and RColorBrewer were used to generate the heatmap of DEGs. Normalized reads counts of these genes were extracted from the input matrix, then a z-score were calculated for visualizing these DEGs in a heatmap. 
### 3.3.4 GSEA
biomaRt, tidyverse, clusterProfiler, org.Hs.eg.db were used to perform a GSEA with DEGs for finding significant GO terms. Same procedure was also applied to up-regulated genes and down-regulated genes, 

## 3.4 Results
In this assignment, we identified 831 DEGs with 423 down-regulated genes and 408 up-regulated genes, respectively. From the volcano plot, we can see that most of these DEGs have a logFC in the region between 2 and 4. Only a handful genes with a logFC larger than 6. The heatmap shows the clusters of DEGs. From the heatmap, we can clearly see that the control group is different from the treatment group. Some low expressed genes in control groups increased the gene expression in the treatment group, and vice versa. In the GESA analysis, 393 GO terms were significantly identified by all DEGs. However, when we only use the up-regulated genes, there is only 206 significant GO terms while no significant GO terms were identified with only the down-regulated genes. 

## 3.5 Conclusion
From this assignment, I learnt how to perform an analysis for identifying differentially expressed genes from a simple experiment design, i.e., control vs. treatment without any other confounding variable. In addition, I learn how to use ggplot and gplots to generate a volcano plot and heatmap to show the DEGs. Then, I obtained how to do a GSEA in R by using clusterProfiler and org.Hs.eg.db packages. The interesting part is when I used different genes to run the GSEA, the corresponding results are also different. In future, I would like to learn how to visualize the GSEA result in a proper way and discover the reason that caused the different GESA results when using different genes. 

## 3.6 References
1.	Wickham, H. (2016). ggplot2: elegant graphics for data analysis. springer.
2.	Smedley, D., Haider, S., Ballester, B., Holland, R., London, D., Thorisson, G., & Kasprzyk, A. (2009). BioMart–biological queries made easy. BMC genomics, 10(1), 1-12.
3.	Yu, G., Wang, L. G., Han, Y., & He, Q. Y. (2012). clusterProfiler: an R package for comparing biological themes among gene clusters. Omics: a journal of integrative biology, 16(5), 284-287.
4.	Warnes, M. G. R., Bolker, B., Bonebakker, L., Gentleman, R., & Huber, W. (2016). Package ‘gplots’. Various R programming tools for plotting data.

# Non-Threshold Enrichment Analysis and Visualization

## 4.1 Objective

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
* Chosen question.

Other: 
* Address all questions in the assignment instruction. 
* Hand in the .rmd file as well as the knitted .html file. 
* Briefly Summarize the previous results. 
* Create link to the html notebook on the readme on GitHub.

## 4.2 Duration

Estimated: 8h

Actual: 10h

## 4.3 Procedure

### 4.3.1 Read and Practice
Read the Nature Protocols paper carefully and follow the procedure part step by step to analyze the example ovarian cancer data. Read the original paper and its relevant papers again to look for any missed information, especially in the method details and the graphs.

### 4.3.2 Perform GSEA Analysis
Load the up-regulated ranked data (by logFoldChange) together with the gene sets from the Bader Lab containing GO biological process, no IEA and pathways into GSEA. Adjust parameters such as analysis name, max and min gene set size, permutation, output folder, etc. Then click on the run button. Summarize the data, answer the questions according to the objective, and screenshot the figures.  

### 4.3.3 Perform Cytoscape Analysis
Open the Cytoscape and the Enrichment Map, load the GSEA result data from last step. Adjust the parameters, such as FDR q-value, p-value, metric, edge similarity value and NES and record it. Select all nodes and record the number, then deselect the nodes and select all edges, and record the number. Download and open the AutoAnnotate application of Cytoscape, use the default parameters to annotate the map and record it. Use the AutoAnnotation to collapse the view for a publication ready figure and screenshot it.

### 4.3.4 Interoperation
Search on GEO and Google Scholar for supporting materials. Study on the themes, and the transcription factors, microRNAs, drugs related to the  network. Cite all the references.

### 4.3.5 Organizing
Using Rmarkdown to organize works (answers, tables, figures, legends, etc.), add bibliography using bibtex from google scholar and knit the Rmarkdown file to html. Then submit.


## 4.4 Conclusion

The Cytoscape crashed several times and sometimes it shows double on the annotation. I learned to close the whole app and redo. Once I couldn't find the Enrichment App, but then learned from Prof.Isserlin where it is. 
<img width="207" alt="截屏2022-04-06 下午3 33 52" src="https://user-images.githubusercontent.com/29929046/162054942-911e7faa-4483-4ca7-bf4a-c37acd458bb9.png">

Took a little bit of time adjusting the font size and scale to make it proper.

There was another unpublished paper prior to the original Cell paper, but not very informative. Took long time reading it carefully while there wasn't any bioinformatic related part in it.


## 4.5 Reference
@article{subramanian2005gene,
  title={Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles},
  author={Subramanian, Aravind and Tamayo, Pablo and Mootha, Vamsi K and Mukherjee, Sayan and Ebert, Benjamin L and Gillette, Michael A and Paulovich, Amanda and Pomeroy, Scott L and Golub, Todd R and Lander, Eric S and others},
  journal={Proceedings of the National Academy of Sciences},
  volume={102},
  number={43},
  pages={15545--15550},
  year={2005},
  publisher={National Acad Sciences}
}

@article{mootha2003pgc,
  title={PGC-1$\alpha$-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes},
  author={Mootha, Vamsi K and Lindgren, Cecilia M and Eriksson, Karl-Fredrik and Subramanian, Aravind and Sihag, Smita and Lehar, Joseph and Puigserver, Pere and Carlsson, Emma and Ridderstr{\aa}le, Martin and Laurila, Esa and others},
  journal={Nature genetics},
  volume={34},
  number={3},
  pages={267--273},
  year={2003},
  publisher={Nature Publishing Group}
}

@article{liberzon2011molecular,
  title={Molecular signatures database (MSigDB) 3.0},
  author={Liberzon, Arthur and Subramanian, Aravind and Pinchback, Reid and Thorvaldsd{\'o}ttir, Helga and Tamayo, Pablo and Mesirov, Jill P},
  journal={Bioinformatics},
  volume={27},
  number={12},
  pages={1739--1740},
  year={2011},
  publisher={Oxford University Press}
}

@article{liberzon2015molecular,
  title={The molecular signatures database hallmark gene set collection},
  author={Liberzon, Arthur and Birger, Chet and Thorvaldsd{\'o}ttir, Helga and Ghandi, Mahmoud and Mesirov, Jill P and Tamayo, Pablo},
  journal={Cell systems},
  volume={1},
  number={6},
  pages={417--425},
  year={2015},
  publisher={Elsevier}
}

@article{merico2010enrichment,
  title={Enrichment map: a network-based method for gene-set enrichment visualization and interpretation},
  author={Merico, Daniele and Isserlin, Ruth and Stueker, Oliver and Emili, Andrew and Bader, Gary D},
  journal={PloS one},
  volume={5},
  number={11},
  pages={e13984},
  year={2010},
  publisher={Public Library of Science San Francisco, USA}
}

@article{reimand2019pathway,
  title={Pathway enrichment analysis and visualization of omics data using g: Profiler, GSEA, Cytoscape and EnrichmentMap},
  author={Reimand, J{\"u}ri and Isserlin, Ruth and Voisin, Veronique and Kucera, Mike and Tannus-Lopes, Christian and Rostamianfar, Asha and Wadi, Lina and Meyer, Mona and Wong, Jeff and Xu, Changjiang and others},
  journal={Nature protocols},
  volume={14},
  number={2},
  pages={482--517},
  year={2019},
  publisher={Nature Publishing Group}
}

@article{sharma2020human,
  title={Human iPSC-derived cardiomyocytes are susceptible to SARS-CoV-2 infection},
  author={Sharma, Arun and Garcia Jr, Gustavo and Wang, Yizhou and Plummer, Jasmine T and Morizono, Kouki and Arumugaswami, Vaithilingaraja and Svendsen, Clive N},
  journal={Cell Reports Medicine},
  volume={1},
  number={4},
  pages={100052},
  year={2020},
  publisher={Elsevier}
}

@article{shannon2003cytoscape,
  title={Cytoscape: a software environment for integrated models of biomolecular interaction networks},
  author={Shannon, Paul and Markiel, Andrew and Ozier, Owen and Baliga, Nitin S and Wang, Jonathan T and Ramage, Daniel and Amin, Nada and Schwikowski, Benno and Ideker, Trey},
  journal={Genome research},
  volume={13},
  number={11},
  pages={2498--2504},
  year={2003},
  publisher={Cold Spring Harbor Lab}
}

@article{kumar2021disease,
  title={Disease Modeling and Disease Gene Discovery in Cardiomyopathies: A Molecular Study of Induced Pluripotent Stem Cell Generated Cardiomyocytes},
  author={Kumar, Satish and Curran, Joanne E and Kumar, Kashish and DeLeon, Erica and Leandro, Ana C and Peralta, Juan and Williams-Blangero, Sarah and Blangero, John},
  journal={International journal of molecular sciences},
  volume={22},
  number={7},
  pages={3311},
  year={2021},
  publisher={Multidisciplinary Digital Publishing Institute}
}

@article{perez2021sars,
  title={SARS-CoV-2 infection of human iPSC--derived cardiac cells reflects cytopathic features in hearts of patients with COVID-19},
  author={Perez-Bermejo, Juan A and Kang, Serah and Rockwood, Sarah J and Simoneau, Camille R and Joy, David A and Silva, Ana C and Ramadoss, Gokul N and Flanigan, Will R and Fozouni, Parinaz and Li, Huihui and others},
  journal={Science translational medicine},
  volume={13},
  number={590},
  pages={eabf7872},
  year={2021},
  publisher={American Association for the Advancement of Science}
}

@article{filatov1999troponin,
  title={Troponin: structure, properties, and mechanism of functioning},
  author={Filatov, VL and Katrukha, AG and Bulargina, TV and Gusev, NB},
  journal={Biochemistry c/c of Biokhimiia},
  volume={64},
  pages={969--985},
  year={1999},
  publisher={PLENUM PUBLISHING CORPORATION}
}




