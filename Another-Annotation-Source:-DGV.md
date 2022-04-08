
**[The original journal entry can be found here](https://github.com/Xinyi371/Xinyi_Zhang/wiki/Annotation-Source:--PIR-(NBRF))**


# DGV -- Database of Genomic Variants

[The source can be found here](http://dgv.tcag.ca/)


## Time

Date Started: Apr 7

Date Ended: Apr 8


## Duration

Estimated: 1h

Actual: 1h


## Questions

### 1. What sort of data is it? What sort of information does it offer us?

* Structural variation in the human genome, which refers to genomic alterations that involve segments of DNA that are larger than >1kb. 
* InDels in 100bp-1kb range. 
* The content of the database is only representing structural variation identified in healthy control samples.
* core visualization tool (gbrowse) to facilitate data analysis and comparison

<img width="674" alt="截屏2022-04-08 下午3 58 02" src="https://user-images.githubusercontent.com/29929046/162517780-bd87aef7-27ce-4e50-ba5e-82bd512c400f.png">

An overall summary of the number of studies and samples reported in the database (MacDonald et al., 2014)

### 2. When and where was it published? Was it published?

* It was originally published in 2002; the new DGV was published on May 12th, 2009 at Sickkids, Toronto.
* It was modified again in 2012, and the most recent entry was added in 2014.
* The related paper was published in January 2014 on _Nucleic Acids Research_.

### 3. Is this annotation set updated regularly or is it a static source?

It is not a static resource. However, it was not updated very often and the most recent entry was added in 2014.

### 4. Where can I find this data?

[The source can be found here](http://dgv.tcag.ca/)

### 5. How is the data formatted and released? Does it exist in some sort of standard file format?

* The data can be stored in nsv, nssv, esv, essv and dgv.
* Users are also allowed to save output in standard file format such as csv, excel or PDF file. 

### 6. What identifiers are associated with these annotations?

The identifiers are : 
* NCBI structural variant (variant region)
* NCBI ssv (variant call)
* EBI structural variant (variant region)
* EBI ssv (variant call) 
* DGV merged variant (generated if two or more variant regions share >70% reciprocal overlap within a study). 


## Reference

MacDonald, J. R., Ziman, R., Yuen, R. K., Feuk, L., & Scherer, S. W. (2014). The Database of Genomic Variants: a curated collection of structural variation in the human genome. Nucleic acids research, 42(D1), D986-D992.