## Clustering
There are two classes of problems extensively addressed in the genomic data field: **supervised** and **unsupervised** problems.  We talk about **unsupervised** problems when we do not know beforehand (or it is not part of our hypothesis) the structure of classes that our data set has. 

Typical examples of unsupervised problems would be the definition of the molecular variability of a population of bacteria, or finding the groups of co-expressing genes. In none of these cases we know beforehand if we are going to find one unique group of homogeneous individuals or many groups, and we do not have an idea of how many individuals per group we are going to find (in case of discovering groups). This type of problems are known as **unsupervised or class discovery** problems.

* **[Methods - Input form - Output results](Tutorial Clustering)** 



## Class prediction

* **[Methods - Input form - Output results](Tutorial Class prediction)** 


## Differential Expression

When performing an experiment with different conditions, scientists are expecting to determine the changes occurring in the cells at the expression level of genes or transcripts. This is achieved by searching for differentially expressed genetic features, that is, features with levels of expression significantly different.

**Babelomics** allows us to perform differential expression analyses for Microarray and RNA-Seq data. 

### Arrays
**Babelomics**' set of tools for differential gene expression analysis for microarrays allows us to adress **three** different _experimental contexts_ :
 
1. **You can find genes differentially expressed in one, between two or more than two classes.** 

2. Another kind of data that you can handle with our tools are those concerned with differential **gene expression related to a continuous variable**. 

3. Other analysis that can be done is to explore **gene expression related to a survival time**.


* **[Methods - Input form - Output results](Tutorial Differential Expression for arrays)** 




###  RNA-Seq

The differential expression tool for RNA-Seq in **Babelomics** allows us to compare the expression of a genetic feature (gene, transcript, etc.) between two different cases. 

**INPUT** 

Input data should be a raw counts matrix upload as the data type *expression data matrix*. See data types [here](Data Types).

**STEPS**

1. Choose data set of **raw counts** among the data sets you have already upload to your personal user folder. Data should NOT be normalized. 
2. If desired, select normalization method. Available normalization methods can be reviewed [here](Differential Expression for RNA-Seq). We recommend to use a normalization method.
3. Select multiple test-correction method. This is the method used by R to adjust the p-values.
4. Select the value of the adjusted p-value. 
5. Select the output folder. **REMEMBER: Use a different folder for each job.**
6. Choose job name and specify a description for the job if desired.
7. Press Run button.

**OUTPUT**

* Input parameters: Gives information about the parameters used as input.
* Voom graphics: MDS plot and mean-variance relation output by the `voom` function. 
* diffexp_Sig_results.txt: Text file containing the name, statistic, p-value and adjusted p-value of each significantly differentially expressed feature. 
* Heatmap: Heatmap of the significantly differentially expressed features. A maximum of 100 features are included in the heatmap. If there are more than 100 differentially expressed genes, the 100 more significant are selected, conserving the proportion of up- and down-regulated genes present in the set of differentially expressed genes. 


* **[Methods - Input form - Output results](Tutorial Differential Expression for RNA-Seq)** 




###  RNA-Seq

The differential expression tool for RNA-Seq in **Babelomics** allows us to compare the expression of a genetic feature (gene, transcript, etc.) between two different cases. 

**INPUT**

1. Choose data set of **raw counts** among the data sets you have already upload to your personal user folder. Data should NOT be normalized. 
2. If desired, select normalization method. Available normalization methods can be reviewed [here](Differential Expression for RNA-Seq). We recommend to use a normalization method.
3. Select multiple test-correction method. This is the method used by R to adjust the p-values.
4. Select the value of the adjusted p-value. 
5. Select the output folder. **REMEMBER:** Use a different folder for each job. 
6. Choose job name and specify a description for the job if desired.
7. Press Run button.

**OUTPUT**

Click [here](rna-diffexp_results) to see the results of the tool. 


* **[Methods - Input form - Output results](Tutorial Differential Expression for RNA-Seq)** 






## References


