## A. Methods

The purpose of this set of tests is to study association between genotype (SNP variant) and phenotype (case/control). 

#### Chi-square case/control

The *chi-square test statistic* determines whether there is association between a particular SNP variant and phenotype (cases and controls). Or said differently, with this test we check if there is difference between the allele proportion presence on the phenotype variable (case and control). If the pvalue < 0.05, the null hypothesis of to not have association between variables is unlikely to be true and then we reject the null hypothesis. 
For every SNP, the chi-square test statistic builds a 2x2 contingency table by counting the number of times each possible allele SNP appears in a case or control sample.

*HINT*: When there is a *small number of counts* in the table, the use of the *chi-square test statistic may not be appropriate*. Specifically, it has been recommended that this test not be used if any cell in the table has an expected count of less than one, or if 20 percent of the cells have an expected count that is greater than five. Under this scenario, the _Fisher's exact_ test is recommended for conducting tests of hypothesis.

 
#### Fisher's exact

This test is similar than the *Chi-square test* but in the case of to have a small sample size, it is better to use Fisher's exact test than Chi-squared. 

#### Linear

This test allows for *multiple covariates* when testing for *quantitative trait* SNP association, and for interactions with those covariates. 

#### Logistic

The logistic regression test is similar than the *linear* but instead of testing for quantitative trait it is for *disease trait* SNP association.

#### TDT

We will use this test only for family-based association (eg. trios) testing for disease traits. 



## B. Input form

#### Online examples
Here you can load small datasets from our server. You can use them to run examples and see how the tool works. Click on the links to load the data.

* Example1: *Association analysis: chi-square test* The zip file contains the *ped* and *map* files. With this analysis we can study whether there is association between SNPs and case/control samples using the chi-squared test.
* Example2: *Association analysis: fisher test* The zip file contains the *ped* and *map* files. With this analysis we can study whether there is association between SNPs and case/control samples using the Fisher test.

#### Data

The data we need to work out with should be in a **compressed** archive containing two (a *ped* and a *map*) files. PED and MAP files are plain text files; PED files contain genotype information (one person per row) and MAP files contain information on the name and position of the markers in the PED file. 
**Babelomics** can read **.zip**, **.gz** and **.tar.gz** files but needs to be able to uncompressed data _without finding any folder structure_. 
  
There are two ways to choose data, one selecting from the *browse server* where one should have previously uploaded data, or secondly, directly uploading data clicking on the *Upload [genotype]* label and then selecting the data from its computer.

#### Association test

We need to select one of the following tests: 
* *Chi-square case/control*: to test whether there is association between the two classification variables (phenotype and genotype). (To know whether to reject the null hypothesis that there is no association between variables).
 
* *Fisher's exact*: this test is similar than the *Chi-square test* but in the case of to have a small sample size, it is better to use Fisher's exact test than Chi-squared. 

* *Linear*: this test allows for *multiple covariates* when testing for *quantitative trait* SNP association, and for interactions with those covariates. 

* *Logistic*: the logistic regression test is similar than the *linear* but instead of testing for quantitative trait it is for *disease trait* SNP association.

* *TDT*: we will use this test only for family-based association (eg. trios) testing for disease traits. 

#### Minor allele frequency
The minor allele frequency (*MAF value*) is used to filter SNPs on the basis of MAF value, it means only include SNPs with MAF >= "MAF value". The default value is 0.02. 

This quantity is based only on founders (i.e. individuals for whom the paternal and maternal individual codes are both 0).



####  Job
** *Job name*. Give a short name to your analysis job
** *Job description*. You can use this section to document further the characteristics of this analysis

Its aim is to help you identifying the analysis you are running and distinguishing between several analysis.
To set the *name* is *mandatory* but you can leave the description empty if you do not want to use it.

#### Run

Once all options are set you can run the job. You may get some *error* message if some parameters are not properly set. If you do, just check the options you have chosen.




## C. Output results

Here you will find the result generated by the association tool, plain-text and space-delimited data *files*. 
After use one of the five proposed methods *Chi-square*, *Fisher*, *Linear*, *Logistic* or *tdt* you will get 3 links to different files, where the first link gets the main info of the results. 
Most files will have the same number of fields per line and will have the field names in the first line, facilitating use of a spreadsheet to view and process the results.


#### Files


* *Association result file* (the output files can be [[plink.assoc]], [[plink.fisher]], [[plink.assoc.linear]], [[plink.assoc.linear|plink.assoc.logistic]] or [[plink.tdt]]):
This file contains the statistics obtained for all SNPs when applying any test (remember that we do a test par each SNP). When we use the linear or logistic test we obtain a model for each SNP.

* *List of heterozygous haploid genotypes* ([[plink.hh]]) 
This file contains a list of heterozygous haploid genotypes as the name itself indicates.

* *log file from PLINK* ([[plink.log]]):
This file contains the history of the different steps that association process has carried out. Very useful when a process is not working to see in which step has stopped the process.



#### Other actions

* *Input data form*: _Association Analysis tool_ opens the **input form** with the same parameters that the user used for this experiment before. It is a feature to permit the re-running of the same experiment but varying some of the parameters of the experiment or the methodology used before.