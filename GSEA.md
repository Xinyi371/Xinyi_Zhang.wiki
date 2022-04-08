
_(This is a revised homework)_

# Objective

* Perform a GSEA pre-ranked analysis using given ranked list (mesenchymal genes with positive scores and immunoreactive with negative scores).
* Make sure GO biological process is applied, IEA and pathways are not contained.
* The size of gene sets should between 15 and 200 with permutation.
* Answer the questions.

The main goal of this assignment is to practice non-threshold enrichment analysis and to understand better on how it is different from the threshold enrichment.

# Time

Date started: Mar 21

Date Ended: Mar 22

# Duration

Expected: 2 hours

Actual: 2 hours

# Procedure

1. Download and install GSEA.
2. Download the data files from the Bader Lab.
3. Run GSEA with the parameters stated in the objectives as mentioned in the class.
4. Click on the _Success!_ button and go to the index.html
5. Look at the results carefully and record, answer questions.

# Results

## What is the top gene set returned for the Mesenchymal sub type?

Hallmark Epithelial Mesenchymal Transition MSIGDB C2

<img width="1421" alt="截屏2022-04-08 下午2 45 03" src="https://user-images.githubusercontent.com/29929046/162502741-f876e907-9f6d-4800-aec8-82bf9610d3f2.png">


### What is the top gene associated with this geneset?

The top gene associated with this gene set is FBN1.

### What is its p-value, ES, NES and FDR associated with it?

p-value: 0.00
ES: 0.86
NES: 2.54
FDR: 0.00

### How many genes in its leading edge?

144

## What is the top gene set returned for the Immunoreactive sub type?

The top gene set returned is Hallmark Interferon Alpha Response MSIGDB C2.

<img width="1399" alt="截屏2022-04-08 下午2 44 44" src="https://user-images.githubusercontent.com/29929046/162502778-75688b46-3526-4aea-b7fa-48fc10874ea5.png">


### What is the top gene associated with this geneset?

The top gene associated with this gene set is PROCR.

### What is its p-value, ES, NES and FDR associated with it?

p-value: 0.00
ES: -0.86
NES: -2.94
FDR: 0.00

### How many genes in its leading edge?

80

# Conclusion

## Explain the reasons for using each of the above parameters.

### Mesenchymal vs Immuno rank file.

They are two contrast ovarian cancer phenotypes, so good to compare.

### Gene sets from the Bader Lab gene set collection from March 1, 2021 containing GO biological process, no IEA and pathways.

Those gene sets are more robust. 
> Gene sets from the Bader Lab that contain GOP biological process are compiled monthly. 
> Gene sets after March 1, 2021 are more up to date. 
> They are also updated frequently.
> IEA is inferred from electronic annotation, so gene sets with IEA have been annotated by other sources and are not 
original.

### Maximum geneset size of 200.

Gene sets larger than 200 are not efficient on running time since the program requires large memory.

### Minimum geneset size of 15.

* Gene sets smaller than 15 are not convenient for permutation. 
* The data noise can also be increased to an unacceptable range when the sample size is too small.

### Gene set permutation.

* The running time of GSEA program is based on the number of permutations as mentioned in class. 
* Also because we are using a range list instead of phenotype annotation which is not optimized for RNAseq data.

# Discussion

* The nature protocol paper is a very good source on the insights of GSEA and other down stream analysis. 
* If the data set doesn't work, we can change the max to 500.
* Need to select "No_Collapse" or it will fail. (This is different from the paper since it was in an early version.)

<img width="738" alt="截屏2022-04-07 下午4 20 13" src="https://user-images.githubusercontent.com/29929046/162360197-33632a6b-dab1-4a57-9e11-13801e745f73.png">

* Better install the newest java version.
* Better create two empty folders one for input and the other one for result.
* The result file can always be found as index.html in the result folder.

# Reference

Reimand, J., Isserlin, R., Voisin, V., Kucera, M., Tannus-Lopes, C., Rostamianfar, A., Wadi, L., Meyer, M., Wong, J., Xu, C., Merico, D., &amp; Bader, G. D. (2019). 

Pathway enrichment analysis and visualization of OMICS data using G:Profiler, GSEA, Cytoscape and EnrichmentMap. Nature Protocols, 14(2), 482–517. https://doi.org/10.1038/s41596-018-0103-9 
