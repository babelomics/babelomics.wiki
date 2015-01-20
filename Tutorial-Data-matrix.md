h1. Preprocessing web form

!preprocessing.png!



h2. Log transformation

This function calculates the logarithm of the expression values. You can select the base you prefer for this.



h2. Merge replicates

This function looks for replicated clones (ids, genes...) and merge their patterns. You can choose between averaging the original patterns or getting the median.


h2. Filter missing values

This option is intended for removing the patterns with many missing values. You can choose the "Minimum percentage of existing values" you want to impose.

For example, if you have a dataset with 10 conditions and you set up the minimum percentage of existingvalues] you want to impose.

For example, if you have a dataset with 10 conditions and you set up the minimum percentage of existing values to 70%, all the patterns with less than 7 existing values will be removed, i.e., all the patterns with more than 3 missing values will be removed.

This function looks for replicated clones (ids, genes...) and merge their patterns. You can choose between averaging the original patterns or getting the median.


h2. Impute missing values

This function fills out missing values. Several algorithms are available:

    * *fill with zeros*: replace missing values by zeros. This is the simplest option and we do not recommend to use it unless you really know what you are doing

    * *fill with row average*: replace missing values by the. row average. This option is better than the first one but again we do not recommend to use it unless you really know what you are doing

    * *fill with row median*: replace missing values by the. row median. This option is better than the first one but again we do not recommend to use it unless you really know what you are doing

    * *KNNimpute*: replace missing values by the average value of the K nearest patterns. You need at least 5 non-mising values for imputing the rest of the pattern. Good values for K are around 15. 

See Troyanskaya et al. (2001) Missing value estimation methods for DNA microarrays. Bioinformatics 17 (6), pp. 520-525


h2. Filter genes by names

This option will remove all the genes that are  present in the extra list you upload. 

----

See *[[preprocessing_data_matrix_methods|METHODS]]* section for details on the algorithms.

See *[[preprocessing_data_matrix_output|RESULTS]]* section for details on the result data.








h1. Preprocessing data matrix methods

Preprocessing a data matrix yield an other data matrix with transformed measurements.

The processed matrix is stored in a new *text* file *tab* delimited.


In this file:

* Arrays or samples are arranged in *columns*.
* Genes, spots or features are set in *rows*.
* Some *header lines* may be included at the beginning of the file. They will all start by *#.*
* One of those _header lines_, starting by *#NAMES* will contain the *names* of the arrays in your dataset.
* The first column contains *feature identifiers*. For Agilent one color arrays, Babelomics tries to figure out which is the _best_ feature id among those provided within the raw data files. Some other feature ids will we reported in the Feature Data File.
