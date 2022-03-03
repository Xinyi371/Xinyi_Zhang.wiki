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
### 2.4.6 Results
Overall, the dataset was pretty fine, as there were no missing values in the data, and no genes were duplicated, but the boxplots shows that there were some outliers in the data for variable “Number of SARS – Covid Cases”, and these were removed using boxplots, as first, I have identified the outliers then removed by filtering them. Before normalizing, I have plotted the results through histograms, and found the variables as skewed, that’s why I used “log”to make them approximately normal.
### 2.4.7 Conclusion
The assessment provides a great chance of learning to work in R friendly environment, as I have done R – Coding, and formatted tables within R. Additionally, I have learned how to clean, normalize, and process the data using R, and the best thing I have learned is visualization of data through boxplots, and histogram. In future, I will try to extend the analysis using advanced tools in R.

## 2.5 References
[1] Grant, R. A., Morales-Nebreda, L., Markov, N. S., Swaminathan, S., Guzman, E. R., Abbott, D. A., ... & NU SCRIPT Study Investigators. (2020). Alveolitis in severe SARS-CoV-2 pneumonia is driven by self-sustaining circuits between infected alveolar macrophages and T cells. bioRxiv.
[2] Zhu, Y., Davis, S., Stephens, R., Meltzer, P. S., & Chen, Y. (2008). GEOmetadb: powerful alternative search engine for the Gene Expression Omnibus. Bioinformatics, 24(23), 2798-2800.
[3] Wickham, H., & Wickham, M. H. (2017). Package tidyverse. Easily Install and Load the ‘Tidyverse.