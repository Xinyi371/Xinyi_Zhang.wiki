## Duration

Expected: 1h

Actual: 0.5h


## Time

Date Started: Apr 8

Date Ended: Apr 8


## Objective

Refresh R skills and get prepared for future. Since it is a widely used tool in both Bioinformatics and statistics, it is important to always be progressing.


## Procedure

1. Went back to the quiz to look at the wrong answers.
2. look at the comments to find some insights.


## Conclusion 

<img width="650" alt="截屏2022-04-08 下午4 28 02" src="https://user-images.githubusercontent.com/29929046/162525748-922734a0-016e-4851-8d46-f2e5fbd51189.png">


* **R expression to myIDs expression change, from lowest change to highest change**: It doesn't matter if you use log2, log, log10 or not log at all.  It will sort the exact same way irrespective of which you use. Better to specify parameters than relying on the defaults. 
* **R expression that returns all gene names which have a greater than 3-fold expression change**: Have to use log2 to generate fold change.
* **Statement to get the number of genes in each of your pathways**: names(pathways) <- lapply(pathways, function(x){x$name})
* **You read the file "../data/9606.protein.links.v10.txt" . Where is this file located on your computer?** In the data folder which is in the parent directory of current working directory.


