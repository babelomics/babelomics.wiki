Available Data for Examples


------------------------------
**Clustering**:
- [sample_data/clustering/fibro.txt](sample_data/clustering/fibro.txt)
- [sample_data/clustering/random_array.txt](sample_data/clustering/random_array.txt)
- [sample_data/clustering/zebrafish_embryo.txt](sample_data/clustering/zebrafish_embryo.txt)

_Data type_:  [Data matrix, Expression](data-matrix-expression)

------------------------------
**Class prediction**:
- [sample_data/predictor/datatestgolub.txt](sample_data/predictor/datatestgolub.txt)
- [sample_data/predictor/datatraingolub.txt](sample_data/predictor/datatraingolub.txt)

_Data type_:  [Data matrix, Expression](data-matrix-expression)


------------------------------
**Single enrichment**:
- [sample_data/enrichment_analysis/diauxic.txt](sample_data/enrichment_analysis/diauxic.txt)
- [sample_data/enrichment_analysis/fatigo_apoptosis.txt](sample_data/enrichment_analysis/fatigo_apoptosis.txt)
- [sample_data/enrichment_analysis/fatigo_chr19.txt](sample_data/enrichment_analysis/fatigo_chr19.txt)
- [sample_data/enrichment_analysis/fatigo_example.1.txt](sample_data/enrichment_analysis/fatigo_example.1.txt)
- [sample_data/enrichment_analysis/fatigo_example.2.txt](sample_data/enrichment_analysis/fatigo_example.2.txt)
- [sample_data/enrichment_analysis/init_genes_cluster1.txt](sample_data/enrichment_analysis/init_genes_cluster1.txt)
- [sample_data/enrichment_analysis/init_genes_cluster2.txt](sample_data/enrichment_analysis/init_genes_cluster2.txt)
- [sample_data/enrichment_analysis/sporulation_all_but_clu42.txt](sample_data/enrichment_analysis/sporulation_all_but_clu42.txt)
- [sample_data/enrichment_analysis/sporulation_clu42.txt](sample_data/enrichment_analysis/sporulation_clu42.txt)

_Data type_: [ID list, Id](Id)

------------------------------

**Network enrichment**:
- [sample_data/snow/ageing_brain_dn.txt](sample_data/snow/ageing_brain_dn.txt)
- [sample_data/snow/brca1_overexp_dn.txt](sample_data/snow/brca1_overexp_dn.txt)
- [sample_data/snow/brca1_overexp_up.txt](sample_data/snow/brca1_overexp_up.txt)
- [sample_data/snow/brca1_sw480_up.txt](sample_data/snow/brca1_sw480_up.txt)
- [sample_data/snow/brca2_brca1_up.txt](sample_data/snow/brca2_brca1_up.txt)
- [sample_data/snow/et743_resist_dn.txt](sample_data/snow/et743_resist_dn.txt)
- [sample_data/snow/hdaci_colon_cur2hrs_up.txt](sample_data/snow/hdaci_colon_cur2hrs_up.txt)
- [sample_data/snow/hematop_stem_all_up.txt](sample_data/snow/hematop_stem_all_up.txt)
- [sample_data/snow/oldage_dn.txt](sample_data/snow/oldage_dn.txt)
- [sample_data/snow/p21_p53_any_dn.txt](sample_data/snow/p21_p53_any_dn.txt)
- [sample_data/snow/serum_fibroblast_cellcycle.txt](sample_data/snow/serum_fibroblast_cellcycle.txt)

_Data type_: [ID list, Id](Id)

------------------------------

**Gene set enrichment and & Gene set network enrichment**:
- [sample_data/ranked/fluorouridine.txt](sample_data/ranked/fluorouridine.txt)
- [sample_data/ranked/phenanthroline.txt](sample_data/ranked/phenanthroline.txt)
- [sample_data/ranked/sulmazole.txt](sample_data/ranked/sulmazole.txt)

_Data type_: [ID list, Ranked](Ranked)

------------------------------
<br>

**More example datasets**

Here you can download some example datasets to work with different analysis modules  in Babelomics. For example, **normalized data** are the input for pre-processing, clustering, differential expression or  class  prediction analysis. You can find several **raw data** of several platforms (Agilent, Affymetrix,...) to try several normalization methods:

<br>


##### 1. Human Embryonic Stem Cells Under Hypoxia Conditions
A time course study. 16 Agilent one-color arrays.

- [Raw data](sample_data/hypoxia/hypoxia.zip):  16 Agilent arrays. Raw data files + sample information are provided in a _zip_ file. (143 MB). 
- [Design of experiment](sample_data/hypoxia/development_design.xls)
- [Sample information](sample_data/hypoxia/hypoxia_sampleinfo.txt): classification information of each sample (array). In a _tab_ delimited _text_ file.
- [Normalized data](sample_data/hypoxia/development_agilent_quantiles.txt): using _agilent_ background correction and _quantiles_ between array normalization.  _Tab_ delimited _text_ file. (8.000 genes)

<br>


#####2.  Peripheral Blood Mononuclear Cells After Maternal Separation
Two class comparison using two color microarray with a common reference design. 10 GenePix GPR two color expression arrays from van [Heerden et al.](http://bioinfo.cipf.es/node/730)

- [Raw data](sample_data/mononuclear_cells/mononuclear_cells.zip)
- [Sample information](sample_data/mononuclear_cells/mononuc_cells_sampleinfo.txt): classification information of each sample (array). In a _tab_ delimited _text_ file.
- [Normalized data](sample_data/mononuclear_cells/mononuclear_cells_normexp_printtiploess_quantiles.txt): using these normalizations methods: _normexp, printtiploess_ and _quantiles_ between arrays.  _Tab_ delimited _text_ file. 



   
<br>


#####3. Rheumatoid Arthritis and Osteoarthritis Study

_Three class comparison_. 15 Affymetrix expression arrays from two disease conditions and a control. Data taken from [GEO GSE1786](http:_www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE1786).

- [Raw data](sample_data/rheumatoid_arthritis/rheumatoid_arthritis.zip): 15 Affymetrix U133A raw data files (CEL files) + sample information are provided in a zip file. (46 MB).
- [Sample information](sample_data/rheumatoid_arthritis/rheumatoid_arthritis_sampleinfo.txt): array classification in a tab delimited text file.
- [Design of experiment](sample_data/rheumatoid_arthritis/arthritis_design.xls)
- [Normalized data](sample_data/rheumatoid_arthritis/rheumatoid_arthritis_rma.txt): using rma method. Tab delimited text file.

<br>

#####4. Gene Expression in Healthy Trained and Sedentary Males

- [sample_data/trained_sedentary/trained_sedentary_rma.txt](sample_data/trained_sedentary/trained_sedentary_rma.txt)
- [sample_data/trained_sedentary/trained_sedentary_sampleinfo.txt](sample_data/trained_sedentary/trained_sedentary_sampleinfo.txt)
- [sample_data/trained_sedentary/trained_sedentary.zip](sample_data/trained_sedentary/trained_sedentary.zip)

<br>

#####5. Apocrine Breast Cancer Tumours

- [sample_data/apocrine_tumours/apocrine_tumours_rma.txt](sample_data/apocrine_tumours/apocrine_tumours_rma.txt)
- [sample_data/apocrine_tumours/apocrine_tumours_sampleinfo.txt](sample_data/apocrine_tumours/apocrine_tumours_sampleinfo.txt)
- [sample_data/apocrine_tumours/apocrine_tumours.zip](sample_data/apocrine_tumours/apocrine_tumours.zip)

<br>

#####6. Pulmonary Sarcoidosis

- [sample_data/pulmonary_sarcoidosis/rma_sarcoidosis.txt](sample_data/pulmonary_sarcoidosis/rma_sarcoidosis.txt)
- [sample_data/pulmonary_sarcoidosis/sarcoidosis_gse16538_sampleinfo.txt](sample_data/pulmonary_sarcoidosis/sarcoidosis_gse16538_sampleinfo.txt)
- [sample_data/pulmonary_sarcoidosis/sarcoidosis_rma.summary.txt](sample_data/pulmonary_sarcoidosis/sarcoidosis_rma.summary.txt)




<br>

#####7. Hypophariyngeal cancer

- [sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer_rma.txt](sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer_rma.txt)
- [sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer_sampleinfo.txt](sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer_sampleinfo.txt)
- [sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer.zip](sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer.zip)
