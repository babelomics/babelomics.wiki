* [Input form](Single-enrichment#input-form)
* [Methodology](Single-enrichment#methodology)
* [Interpreting the output results](Single-enrichment#interpreting-the-output-results)
* [Citing](Single-enrichment#citing)

***

## Input form

1. **Online examples**.  Here you can load small datasets from our server. You can use them to run examples and see how the tool works. Click on the links to load the data. **Example1**: *motor _vs_ apoptosis*. The two lists contain genes associated to motor and apoptosis processes. With this analysis we can compare the terms enriched in each list and see that the significant terms are clearly associated to their appropriate list.

2. **Define your comparison**. Input data should be a raw counts matrix upload as the data type *ID list*. See data types [here](Data Types).

  Single Enrichment offers two modes to define your comparison:
  - *Id List _vs_ Id List*: computing functional enrichment analysis between two list of identifiers of interest.
  - *Id List _vs_ Rest of genome*: computing functional enrichment analysis of a list of identifiers respect against the rest of the genome.

3. **Select your data**. Here you can select the dataset you want to analyse by single enrichment. You should have uploaded it previously using the _Upload_ or directly from _Select your data_. Your data should be tagged as  _idlist_ data type.

In case the _Id List _vs_ Id List_ has been chosen, the two lists must be selected. When the second list is the rest of the genome or the complementary list of your annotations, _Single Enrichment_ will calculate the second list and the user must supply only the first one.

3.  [Choose options about Fisher test and removing duplicates](Single Enrichment. Options)
4.  [Select databases](Single Enrichment. Databases)
5.  [Fill information job] (Single Enrichment. Fill information job)
7.  Press *Launch job* button.

<br>
#### OUTPUT 
- [Input data] (Single Enrichment. Input data)
- [Summary] (Single Enrichment. Summary)
- [Significant results] (Single Enrichment. Significant results)
- [All results] (Single Enrichment. All results)
- [Annotation files] (Single Enrichment. Annotation files)
- [Other actions] (Single Enrichment. Other actions)

***

|Go back to the [Functional](functional) page|
| -----------:|

|Go back to the [Home](https://github.com/babelomics/babelomics/wiki) page|
| -----------:|