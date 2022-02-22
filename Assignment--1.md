# Objectives:
## Learn from lecture 1-lecture 5 on the materials of data processing.
## Maturely obtain the interested dataset, do data cleaning, data grouping, and normalization.

# Time
expected: 12hr
actual: 48hr
completed on 2022-02-22

#Procedures
## Packages: Load all the required packages including BioMart, BiocManager, EOmetadb, etc.
## Data selection: create a sql search in the GEOmetadb.sqlite, looking for a dataset with a submission date after 2015, associated 
with cancer, homo sapiens, and high-throughput sequencing. The dataset chose is GSE162004, which studied how YTHDF2 inhibits gastric cancer cell growth by regulating the FOXC2 signaling pathway.
### load the data into a vector
## Data cleaning: 
### obtain the dimension and colnames of the dataset. 
### Filter the weakly expressed and noninformative data by using cpms
### create a Pre-normalization data2plot and density plot of the dataset. 
### check duplicated genes: there is no duplicated genes in the dataset.
### Grouping the data by groups
## Data mapping: convert the ensemble ids into HGNC ids. 
## Normalization
### use TMM as a method for normalization.

#Results
Dataset after normalization

#Conclusion
This is an interesting dataset studied the YTHDF2 inhibited regulating the FOXC2 signalling pathway for gastric cancer. I have manipulated data loading, cleaning, and normalization through a series of steps.

#references
reference
Lecture modules:https://q.utoronto.ca/courses/248455/files/19147947?module_item_id=3463364

Shen, X., Zhao, K., Xu, L., Cheng, G., Zhu, J., Gan, L., Wu, Y., & Zhuang, Z. (2021). YTHDF2 Inhibits Gastric Cancer Cell Growth by Regulating FOXC2 Signaling Pathway. Frontiers in genetics, 11, 592042. https://doi.org/10.3389/fgene.2020.592042
