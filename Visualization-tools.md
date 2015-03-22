Babelomics integrates some useful visualization tools:
* [Genome viewer Genome Maps](Visualization-tools#genome-maps):
* [Network viewer](Visualization-tools#network-viewer):

## Genome Viewer

GenomeMaps ([link to citation](Visualization-tools#citing-genome-maps)) is a fast and user-friendly genome browser that allows real-time navigation along chromosomes and karyotypes of many species, representing different types of data over many types of genomic information. There are numerous pre-configured tracks such as genes, transcripts, SNPs, mutations, miRNA targets, conserved regions or TFBSs.




##### Citing Genome Maps
Medina I., Salavert F., Sanchez R., de Maria A., Alonso R., Escobar P., Bleda M., Dopazo J. **Genome Maps, a new generation genome browser.** _Nucleic Acids Res. 2013 Jul;41(Web Server issue):W41-6. doi: 10.1093/nar/gkt530_ - [NAR](http://nar.oxfordjournals.org/content/41/W1/W41.long) - [PubMed](http://www.ncbi.nlm.nih.gov/pubmed/23748955) - [Google Scholar](https://scholar.google.co.uk/scholar?q=Genome+Maps%2C+a+new+generation+genome+browser&btnG=&hl=en&as_sdt=0%2C5&as_vis=1)


## Network Viewer

Network viewer tool takes advantage of CellMaps and provides a fast and easy to use environment to visualize and edit networks. It comprises 3 components (from the top to the bottom):

1. **Menu bar**, which has the menus for the three main CellMaps functions.
2. **Tool bar**, which includes the options for commonly used functions like editing and configuring the network layouts and its elements.
3. **Network viewer**, the visualization window that displays the network.


### Menu bar

The menu bar has three elements, which takes the three general function menus. 

![menubar image](https://github.com/opencb/cell-maps/wiki/images/menubar.png)

### File

The File menu contains the basic functionality for file management like opening and saving CellMaps **sessions** as .json files and downloading a snapshot of the current network viewer window as an **image**.

![file menu bar]([[images/snow/output/inter_box.png]])

### Network

The Network menu allows you to import networks from external databases such as REACTOME, KEGG and IntAct as well as the functionalities to select network elements or change the network layout. 

![file menu bar](../wiki/images/network.png)

### Attributes

The Attributes menu allows the users to add and edit additional information of the network and its elements.  These attributes can be imported from an user file, an external database or can be created through 
the edition box (more information in the [[Loading and editing attributes]] section). The attributes assigned to the network elements can used to custom the network visual parameters. 

![attributes menu bar](../wiki/images/attributes.png)


### Analysis
The Analysis menu allows users to apply extra functionalities to CellMaps, like performing analysis on the network and its attributes (more information in the [[Analysis]] section).

![plugins](../wiki/images/analysis.png)


***


# Tool bar

The toolbar includes the commonly used functions for editing and configuring the network, nodes and edges. To see the description of each button, put the mouse pointer over and wait momentarily for a tooltip.

![toolbar] (../wiki/images/toolbar.png)


The following table describes each of the toolbar buttons.

Icon | Name | Description
:----: | :--: | :--:
![select mode](../wiki/images/selectmode.png) | Nodes/edges mode  | Select nodes and edges
![network mode](../wiki/images/networkmode.png) | Network mode  | Move the whole network along the canvas
![background mode](../wiki/images/backgroundmode.png) | Background mode  | Select and move the background images
![add](../wiki/images/add.png) | Add mode | Add nodes
![Join](../wiki/images/join.png) | Join mode | Join nodes by an edge
![delete](../wiki/images/deletenode.png) | Delete mode  | Delete the selected node / edges
![Layout](../wiki/images/layout.png) | Layout  | Render the whole graph using different algorithms. Default: force directed
![select](../wiki/images/select.png) | Select | Select nodes, vertices or both
![background](../wiki/images/backgroundbar.png) | Background | Change the color of the background, select a predefined image or upload your own image
![Zoom](../wiki/images/zoombar.png) | Zoom | Increase or decrease the network view
![node name](../wiki/images/nodename.png) | Node Name | Show and edit the name of the selected node
![edge name](../wiki/images/edgename.png) | Edge Name | Show and edit the name of the selected edge
![node shape](../wiki/images/nodeshape.png) | Node Shape | Change the shape of the selected node(s)
![edge shape](../wiki/images/edgeshape.png) | Edge Shape | Change the shape of the selected edge(s)
![size](../wiki/images/size.png) | Node fill color & size | Change the color and size of the selected node(s)
![Stroke size](../wiki/images/strokecolor.png) | Node stroke color & size | Change the border color and size of the selected node(s)
![Edge size](../wiki/images/linewitdh.png) | Edge fill color & size | Change the color and size of the selected edge(s)
![Opacity](../wiki/images/opacity.png) | Opacity  | Changes the transparency of the selected node/edge(s)
![label size](../wiki/images/labelsize.png) | Label size  | Change the font size of the node/edge(s) labels
![search](../wiki/images/search.png) | Search | Search nodes or edges according the node id or an attribute (ex. node name). Also you can choose the color used to highlight your search (orange by default)


***

#Visualization settings box

CellMaps allows the user to configure the visual properties of the network elements (either nodes and edges) by assigning a direct parameter value (default) or creating a visual style dependent on the attributes associated to the network elements (attribute dependent). You will find a full description of these functionalities in the [[Network and attributes visualization]] section.

![Visualization settings](../wiki/images/visualizationsettings2.png)


***


# Network Viewer

The Network Viewer Pane displays all the nodes and edges of the network and it is used to arrange and navigate around the elements of the network. The bottom right rectangle indicates the section of the network  displayed in the network viewer window.

![networkviewer](../wiki/images/networkviewer.png)

***

For a detailed tutorial of CellMaps functionalities, see the following sections:
* [[Loading and editing networks]] Tutorial about how to load or create networks.
* [[Loading and editing attributes]] Tutorial about how to load or create attributes.
* [[Network and attributes visualization]] Describes how to configure the visual style of the network and use the network attributes.
* [[Analysis]] List and description of available analysis

