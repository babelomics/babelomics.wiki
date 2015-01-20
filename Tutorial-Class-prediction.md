=====  Program input  =====


Here is a screenshot of the train interface.

{{:web_form.png|}}


====  Gene expresion file  ====

The file with the gene expression values must be compliant with the Babelomics format, that is, rows represent genes, and columns represent arrays (samples, tissues, individuals, etc.) Array labels can be provided for easier interpretation of the results. To do that, add in the header of the file a line stating by “#NAMES“ or “#names“ and then list one label per array separated by tabulators.


Importants things to take into consideration:

  * missing values are not allowed here. You can use the preprocessor for either get rid of them or imputing the values
  * lines cannot end with a tabulator
  * lines starting with #, distinct than “#NAMES“ or “#names“, will not be considered
  * the first column must be the name of the gene or an id
  * all values are separated by tabulators
====  Class labels  ====

An extra file defining the classes to which the arrays belong to must be provided.

Separate class labels by tab (t), and end the file with a carriage return or newline. No missing values are allowed here. Class labels can be anything you wish; they can be integers, they can be words, whatever.

All labels must be in one line. As before, the line can't end with a tabulator and the lines startong with # will not be considered

This is a simple example of class labels file 

#VARIABLE TUMOR	CATEGORICAL{ALL,AML} VALUES{ALL,ALL,ALL,ALL,ALL,ALL,ALL,AML,AML,AML,AML,AML} DESCRIPTION{}





=====  Worked example  =====


In this example we are going to analyse a dataset from //Golub et al. (1999)//. In that paper they were studying two different types of leukaemia (acute myeloid leukemia (AML) and acute lymphoblastic leukemia (ALL) in order to detect differences between them. This dataset have 3051 genes and 38 arrays, 27 of them labeled as ALL and 11 of them as AML.

Using Prophet we are going to build a predictor to try to distinguish between both classes. In the train file we can see 30 arrays, 22 ALL and 9 AML. The rest, 6 ALL and 2 AML, are in the test file for predicting.

You can find the dataset for this exercise in the following files:

  * The first one is the file to train the predictor:  {{:datatraingolub.txt|}}
  * The second one will be used to predict the classes (test dataset): {{:datatestgolub.txt|}}


=== Some training exercises ===

1) Train with knn: Upload the datafile and select the variable TUMOR
\\
{{:images:predictors:predictor_exercise_form.jpg|}}


In order to get the exercises fast select **5 repeats of 5-fold cross validation**. In this exercise do not select any //feature selection// method.

2) Repeat the exercise but select CFS //feature selection// method, which one works better?  why? how many genes were selected

3) Now  try with svm with no //feature selection// method, which one performs better? SVM or KNN

4) To finish you can try SVM with CFS //feature selection// method, how many features were selected? why it matches KNN with CFS?

5) Finally, which is the bes combination? why is SVM doing better alon than with CFS? 

\\

=== Some test exercises ===

Now we select the option **Train and test** and select datatraingolub and datatestgolub:
\\
{{:images:predictors:predictor_test_form.jpg|}}

We can select KNN without //feaure method// to speed up the exercise.

In order to check the accuracy of prediction you can see the correct labels for the test file:

 ALL	ALL	ALL	ALL	ALL	ALL	AML	AML

Are the predictions right? Do you get the same results with SVM?