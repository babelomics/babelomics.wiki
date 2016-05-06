## Software
Babelomics 5.0 has been mainly written in Java, but for some of the functionalities we have used [_R 3.1.2_](http://cran.r-project.org/) and [_Bioconductor 3.0_](http://www.bioconductor.org/), and also some external Java libraries.

* For *Affymetrix Microarray normalization* [APT 1.12](http://www.affymetrix.com/partners_programs/programs/developer/tools/powertools.affx) and [Affy 1.44.0](http://www.bioconductor.org/packages/release/bioc/html/affy.html) packages are used.
* For the rest of *microarrays data normalization* we have used some homemade scripts build using [Limma](http://www.bioconductor.org/packages/release/bioc/html/limma.html) 3.22.4 and [Biobase 2.26.0](http://bioconductor.org/packages/2.5/bioc/html/Biobase.html)
* [Limma](http://www.bioconductor.org/packages/release/bioc/html/limma.html) 3.22.4 and [Apache Commons Math 2.1](http://commons.apache.org/math/) are used for *differential expression and correlation analysis*.
*  [Weka 3.7](http://www.cs.waikato.ac.nz/ml/weka/) library has been used for some *predictors and clustering analysis*.
*  In Genomics Data, we have used  for  *Association Analysis*: 
    * microarrays data:  [Plink](http://pngu.mgh.harvard.edu/~purcell/plink/) v1.07 
    * sequence data: [AssotesteR 0.1-10](http://cran.r-project.org/web/packages/AssotesteR/AssotesteR.pdf) 
* For cancer data analysis, we integrated [OncodriveFM](http://bg.upf.edu/group/projects/oncodrive-fm.php) v0.6.0 and [OncodriveClust](http://bg.upf.edu/group/projects/oncodrive-clust.php) v0.5.0


## Databases

For many of the analysis a cross reference database and a regulatory and pathway information is needed, here you can find which genomics and functional databases we have integrated to build Babelomics 5.0: 
* [_Ensembl 78 (December 2014)_](http://www.ensembl.org/index.html) and  [_Biomart_](http://www.biomart.org/) were used as main biological databases.
* [_TAIR10 2010-09_](https://www.arabidopsis.org/) for Arabidopsis Thaliana.
* [_RECON1 (December 2014)_](http://bigg.ucsd.edu/models/RECON1) for Genome-Scale Metabolic Network.


Protein-Protein Interaction databases in **SNOW** tool:
* IntAct (IntAct Molecular Interaction Database, http://www.ebi.ac.uk/intact/, doi: 10.1093/nar/gkp878)
* MINT (Molecular INTeraction database, PMCID: PMC1751541)
* BIND (Biomolecular Interaction Network Database, PMID: 12519993)
* DIP (Database of Interacting Proteins, PMCID: PMC102387)
* HPRD (Human Protein Reference Database, doi: 10.1093/nar/gkn892.)


Protein-Protein Interaction databases in **NetworkMiner** tool:
* IntAct (2011-01-19 version)
* MINT (2011-01-19 version)
* BioGRID (version 3.1.72)


