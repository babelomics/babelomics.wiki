## Worked Examples 

### Example 1.   Rheumatoid Arthritis and Osteoarthritis Study 


Download the data from the {{:example_data:rheumatoid_arthritis:arthritis_rma.txt|Rheumatoid Arthritis dataset}}. Open the file with a text editor and see how it looks like.
This data correspond to  15 samples from two conditions: disease and control.

Affymetrix (GeneChip Human Genome U95A Array) platform was used to do the hybridization. The data here presented have been normalized using **rma** methodology implemented in [[Babelomics]] normalization tools.


The **original data,** including .[[CEL]] files and information about the samples, can be downloaded from [[GEO]]. They correspond to the series [[http:*www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE1919|GEO GSE1919]].

We want to analyze differential gene expression between *disease* and *control*. To do this kind of analysis you can use the *two-class* section of the Babelomics Differential Gene Expression module.

**Two steps:**

1. Upload data.
[[http:*babelomics.bioinfo.cipf.es/upload.html |Here]] you can upload data. Data type is "Data matrix expression".

2. Go to the two-classes section of the [[http:*babelomics.bioinfo.cipf.es/expression.html#classcomparison | Babelomics /Expression/Class comparison]] choosing:
- *select your data*: arthritis_rma.txt.
- *select the class to analyze*: arthritis (this variable differenciate two groups: 0 is control, 1 is disease).
- *select test*: ttest.
- *select multiple test correction*: FDR.
- *select adj. p-value*: 0.005.
- Name your job and running!

You will get a graph like this:

{{:images:differential_expression:arthritis_heat_ttest.png?400&direct|}}


This option performs, for each gene, a t-test for the difference in mean expression between the two groups of arrays. T-statistics and p-values are reported.

In the **output file** as well as in the **image**, genes are ranked according to the t-statistic. Genes in the top of the results list are those more expressed in *group 0* (control). Genes in the bottom part of the list are those more expressed in the *group 1* (disease).



### Example 2. Molecular Apocrine Breast Tumor  

Download the data from the {{:example_data:apocrine_rma.txt|Molecular Apocrine Breast Tumor dataset}}. Open the file with a text editor and see how it looks like.
This data correspond to **49 tumors** of breast cancer patients. The tumors are classified into 3** classes**: *apocrine*, *basal* and *luminal*.

Affymetrix (GeneChip Human Genome U133 Array Set HG-U133A) platform was used to do the hybridization. The data here presented have been normalized using **rma** methodology implemented in [[Babelomics]] normalization tools.

The **original data,** including .[[CEL]] files and information about the samples, can be downloaded from [[GEO]]. They correspond to the series [[http:*www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE1561|GSE1561]].

Imagine that we were now interested in finding the genes which expression pattern is more heterogeneous across all three tumors. Such genes could be the ones involved in the processes that differentiate the tumors behavior, having therefore a clinical interest.

To do this kind of analysis you can use the multi-class section of the [[Babelomics]] Differential Gene Expression module.

If you upload the data in Babelomics and you use the multi-class section of the [[http:*babelomics.bioinfo.cipf.es/expression.html#classcomparison | Babelomics /Expression/Class comparison]] choosing the *anova* method, you will get a graph like this:

{{:images:differential_expression:workedexample2_heatmap_anova.png?600&direct|}}


As in the two classes analysis, rows of the grid represents genes and columns represent arrays. In the columns of the right of the table you have the estimates of the F-statistic and the adjusted p-values (FDR).

Genes are ranked according to the significance of the differential expression among groups. Genes on the top of the table are those with more differentiated pattern across tumors. Genes on the bottom of the table are those showing less different pattern between tumors. If you see the results file you will see that genes are ranked in the same way they are in the graph. The results of [[Babelomics]] Differential Gene Expression module in this case arranges the genes from more differentially expressed among the classes to no differentially expressed among them.









## Exercises 

### Exercise 1.  Aged Muscle Dataset

  *Download the data from {{:example_data:trained_sedentary:trained_sedentary_rma.txt|here}}. Open the file with a text editor and see how it looks like. 

  *This data corresponds to 12 samples of human tissue. They were taken from 6 healthy men, aged from 56 to 76, before and after 3 months of physical training.

  *Affymetrix (GeneChip Human Genome U133 Array Set HG-U133A) platform was used to do the hybridization. The data here presented have been normalized using **rma** as implemented in [[Babelomics]] Affymetrix Normalization Tools.

  *The original data, including .[[CEL]] files and information about the samples, can be downloaded from the NCBI repository called Gene Expression Omnibus. They correspond to the series GSE1786.


#### Questions 
**1. Use the data of this example to compare the samples of sedentary men with the trained ones. Use the t-test method and see the results file.** 
- Can you find any gene differentially expressed between the two groups?
- What is the implication of the sign of the estimate of the t-statistic?
- How is the relationship among the estimate of the statistic, the p-values and the adjusted p-values? 


**2. Use limma method to perform the same analysis.** *(Input parameters. Adj.p-value: 0.05  and Multiple-test correction: FDR)*
- Compare the ranking of the genes given by the different methods. Are they very different?
- How many significant genes do you have?
- Change the adj.p-value: 0.1, using "Other actions/Open input form" from the form. Now, how many significant genes do you have?
- Redirect some of the results to FatiGO or FatiScan (the only parameters you need to select is the "Homo sapiens" label in the Organism box and some biological database, for example "GO Biological Process"). Don't worry! We will see these interesting functional tools in the next session.



**3. Suppose that we are interested in finding genes which expression is higher or lower in elderly men than in young men.** 
- What tool do you have to use in Babelomics to evaluate the relationship between the expression of the genes and the age of the men?
- Use different tests. How is the arrangement of the genes in the heatmap?



###  Exercise 2. Molecular Apocrine Breast Tumor Dataset 

  *This is dataset that we used in the worked example 2. 

#### Questions 
**1. Before we used *anova* test to evaluate expression gene between experimental conditions. Repeat the analysis using *limma* test.** (*Input parameters. Adj. p-value: 0.01, multiple test correction:FDR)* 
- How is the arrangement of the genes in the heatmap? 
- How many significant genes do you have?
- Can you indicate the ten genes more differentially expressed? What does it mean in our experimental context?


**2. Now, we are interested in comparing theses conditions by pairs.** *(Input parameters: adj. p-value: 0.01, multiple test correction:FDR)*
- Compare the *basal* tumors with the *luminal* ones. How many genes do you have?
- Can you indicate the ten genes more under-expressed in *luminal*? And the gen more over-expressed in *luminal*?
- Compare the *basal* tumors with the *apocrine* ones.  How many genes do you have?








