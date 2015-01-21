**INPUT** 

Input data should be a **raw counts matrix** upload as the data type *expression data matrix*. See data types [here](Data Types). It should have been edited in the *Edit* tool to include a **categorical attribute with two different cases**.

**STEPS**

1. Choose data set of **raw counts** among the data sets you have already upload and **edited** to your personal user folder. Data should NOT be normalized and the file should have been edited. 
2. If desired, select normalization method. Available normalization methods can be reviewed [here](Differential Expression for RNA-Seq). We recommend to use a normalization method.
3. Select multiple test-correction method. This is the method used by R to adjust the p-values.
4. Select the value of the adjusted p-value. 
5. Select the output folder. **REMEMBER: Use a different folder for each job.**
6. Choose job name and specify a description for the job if desired.
7. Press Run button.

**OUTPUT**

* **Job information**: Gives information about the job.
* **Input parameters**: Gives information about the parameters used as input.
* **Voom graphics**: MDS plot and mean-variance relation output by the `voom` function. For detailed information please refer to the [limma package user's guide](http://www.bioconductor.org/packages/release/bioc/vignettes/limma/inst/doc/usersguide.pdf)
* **diffexp_Sig_results.txt**: Text file containing the name, statistic, p-value and adjusted p-value of each significantly differentially expressed feature. 
* **Heatmap**: Heatmap of the significantly differentially expressed features. A maximum of 100 features are included in the heatmap. If there are more than 100 differentially expressed genes, the 100 more significant are selected, conserving the proportion of up- and down-regulated genes present in the set of differentially expressed genes. 
* **Redirections**: You can redirect the output data to other **Babelomics** tools to continue with your specific analysis pipeline. Concretely, you can
 * Redirect the file of the most UP-regulated genetic features to the *Single Enrichment* tool.
 * Redirect the file of the most DOWN-regulated genetic features to the *Single Enrichment* tool.
 * Redirect the files of the most UP-regulated and DOWN-regulated genetic features to the *Single Enrichment* tool.
 * Redirect the truncated data matrix of the significant genetic features to the *Clustering* tool.
 * Redirect the file with the t-statistics to the *Gene set enrichment* tool





