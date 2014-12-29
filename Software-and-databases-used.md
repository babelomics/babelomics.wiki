## Software
[sds](http://docs.bioinfo.cipf.es/projects/babelomics/wiki/Soft_ddbb_documentation)
Babelomics 5.0 has been mainly written in Java, but for some of the functionalities we have used [_R 3.1.2_](http://cran.r-project.org/) and [_Bioconductor 3.0_](http://www.bioconductor.org/), and also some external Java libraries.

* For *Affymetrix Microarray normalization* "APT 1.12":http://www.affymetrix.com/partners_programs/programs/developer/tools/powertools.affx and "Affy 1.24":http://bioconductor.org/packages/2.5/bioc/html/affy.html packages are used. For the rest of *microarrays data normalization* we have used some homemade scripts build using "Limma":http://bioconductor.org/packages/2.5/bioc/html/limma.html 3.2.1 and "Biobase 2.6.0":http://bioconductor.org/packages/2.5/bioc/html/Biobase.html
* "Limma 3.2.1":http://bioconductor.org/packages/2.5/bioc/html/limma.html and "Apache Commons Math 2.1":http://commons.apache.org/math/ are used for *differential expression and correlation analysis*.
* For *time/dosage analysis* we have used: "maSigPro":http://www.bioconductor.org/packages/2.5/bioc/html/maSigPro.html, "EMV":http://cran.r-project.org/src/contrib/Archive/EMV and "Limma 3.2.1":http://bioconductor.org/packages/2.5/bioc/html/limma.html.
* "Weka 3.7":http://www.cs.waikato.ac.nz/ml/weka/ library has been used for some *predictors and clustering analysis*.
* For Genomics analysis like *Association or Stratification* we have used "Plink":http://pngu.mgh.harvard.edu/~purcell/plink/ v1.07.

## Databases

For many of the analysis a cross reference database and a regulatory and pathway information is needed, here you can find which genomics and functional databases we have integrated to build Babelomics 5.0: 

* _Ensembl 56_:http://sep2009.archive.ensembl.org/index.html and _Biomart_:http://sep2009.archive.ensembl.org/biomart/martview are used as a main biological database, many of the Xref IDs and SNPs inforamtion are extracted from theses databases.
* _Gene Ontology_:http://www.geneontology.org/ used to build theses releases is from December of 2009.
* For regulatory info we have integrated: _ORegAnno Aug 2009_:http://www.oreganno.org/oregano/ and calculated TFSB using _Jaspar 2009_:http://jaspar.cgb.ki.se/ database.
* _Kegg 52.1_:http://www.genome.jp/kegg/, _Reactome 31_:http://www.reactome.org/ and _Biocarta_:http://www.biocarta.com/ are used for pathway extraction.
* For miRNA information and targets _miRBase 14_:http://www.mirbase.org/ has been used.