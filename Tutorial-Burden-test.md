***

#### INPUT 
* [Input data](tutorial-burden-test#input-data)




<br>
#### STEPS
[1. Select your data](tutorial-burden-test#select-your-data)<br>
[2. Select regions of interest](tutorial-burden-test#select-regions)<br>
[3. Choose statistical parameters](tutorial-burden-test#choose-statistical-parameters)<br>
[4. Fill information job](tutorial-burden-test#fill-information-job)<br>
[5. Press *Launch job* button](tutorial-burden-test#press-launch-job-button)<br>

<br>
#### OUTPUT 
- [Input parameters](tutorial-burden-test#input-parameters)
- [Output files](tutorial-burden-test#output-files)




***

<br><br><br>
### INPUT 
#####Input data
* *Input data* should be a  zip file contains the *PED* and *VCF*  files. See data types [here](Data Types).

* PED files contain genotype information (one person per row).

*  **Babelomics** can read **.zip**, **.gz** and **.tar.gz** files but needs to be able to uncompressed data _without finding any folder structure_. 
  


 

<br>
### STEPS
#####Select your data 
First step is to select your data to analyze.

#####Select regions

* Choose the Human genome version: GRCh37 or GRCh38.
* Select the query region: _All protein coding genes_ or a _custom region_.
   


#####Choose statistical parameters

* _Rare allele frequency threshold_

* _p-value_

* _Number of permutarions_.  100 permutations by default. 


#####Fill information job 
* Select the output folder
* Choose a job name
* Specify a description for the job if desired.

#####Press Launch job button
Press launch button and wait until the results is finished. A normal job may last approximately few minutes but the time may vary depending on the size of data. See the state of your job by clicking the jobs button in the top right at the panel menu. A box will appear at the right of the web browser with all your jobs. When the analysis is finished, you will see the label "Ready". Then, click on it and you will be redirected to the results page.
[[images/snow/input/launch.png]]

<br>
### OUTPUT 
#### Input parameters 
In this section you will find a reminder of the parameters or settings you have used to run the analysis.

#### Output files 




<br>

***
|Go back to the [Genomics](genomics) page|
| -----------:|

|Go back to the [Home](https://github.com/babelomics/babelomics/wiki) page|
| -----------:|




