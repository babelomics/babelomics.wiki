## Edit

* **[Input form - Steps - Output results](Tutorial Edit)** 


## RNA-Seq Normalization

**INPUT**

* Matrix of RNA-Seq raw counts, upload as a *Data matrix Expression* data type. The matrix should include a tag indicating the names of the columns. 
* Optionally, the length of the genes or transcripts can be also included, upload as *ID list ranked* data type. For more information in data types please visit [[Data types]].

**STEPS**

1. Select your data to normalize. **REMEMBER: Data type should be *Data matrix Expression*.**
2. If desired, select your data file containing the length of the genetic features. **REMEMBER: Data type should be *ID list ranked*.**
3. Choose normalization method. **Babelomics** can choose the best normalization method for your particular data if you select the option *Choose automatically the normalization method*. For more information about normalization methods please see [here](Preprocessing for RNA Seq).
4. Select the output folder. **REMEMBER: Use a different folder for each job.**
5. Choose job name and specify a description for the job if desired.
6. Press Run button.

**OUTPUT**

* **Job information**: Gives information about the job.
* **Input parameters**: Gives information about the parameters used as input.
* **RNA composition before normalization**:  Only displayed when the length of the genetic features is available. RNA composition plot of the data set before the normalization process is applied. This plot gives information about the [RNA composition bias](Preprocessing for RNA-Seq). For more information on the plot please refer to the [NOISeq package user's guide](http://www.bioconductor.org/packages/release/bioc/vignettes/NOISeq/inst/doc/NOISeq.pdf)
* **RNA composition after normalization**: Only displayed when the length of the genetic features is available. RNA composition plot of the data set after the normalization process is applied. This plot gives information about the [RNA composition bias](Preprocessing for RNA-Seq). For more information on the plot please refer to the [NOISeq package user's guide](http://www.bioconductor.org/packages/release/bioc/vignettes/NOISeq/inst/doc/NOISeq.pdf)
* **Boxplot of expression values before normalization**: Boxplot displaying the distribution of the expression values before the normalization process is applied. Each box represents a sample and the expression values are represented in logarithmic scale.
* **Boxplot of expression values after normalization**: Boxplot displaying the distribution of the expression values after the normalization process is applied. Each box represents a sample and the expression values are represented in logarithmic scale.
* **Normalized data results**: Matrix of the normalized expression values for each genetic feature and sample. It has the same dimension as the input data matrix. The header includes information about the normalization method applied. 

## Microarray - One channel normalization

* **[Input form - Steps - Output results](Tutorial Microarray one channel normalization)** 



## Microarray - Two channels normalization

* **[Input form - Steps - Output results](Tutorial Microarray one channel normalization)** 


## Data matrix

* **[Input form - Steps - Output results](Tutorial Data matrix)** 