Sample input differential gene expression data for E2F3, MYC, and RAS over-expression experiments, as well as regulatory network files, are available through the download page of the [web-app](https://markov.math.umb.edu/app/cie). To run the code as outlined in the following examples, please download the files and use the following hierarchy:

Within the root directory where the R-package is installed create the following directories:
1. KB: This folder will hold network files.
2. DEG: This folder will hold DEG profiles. 

(Corey: Using this folder hierarchy, where we instruct the user where to save the files, we can simply assume that files exists and use relative paths to read them in and run the enrichment. This should not take more than 2-3 lines of code. 

For graphig and enrichment using ChIP filtering stuff you can add them as separate sections: Visualizing the results and Running enrichment on Filtered ChIP-atlas.  Most user will run ternary on tissue corrected ChIP/TRRUST or quaternary on STRING-DB.)
### Methods and Networks

[Directional enrichment on tissue-corrected ChIP-netowrk](#Basic-Analysis-with-Sample-Data)

[Fisher enrichment on TRED network](#Basic-Analysis-with-Sample-Data)

["Mixed" enrichment on STRING-DB](#Basic-Analysis-with-Sample-Data)

[Advanced Analysis - CXCL12 v TGFB](#Advanced-Analysis---CXCL12-v-TGFB)

[Fisher - Filtered ChIP Atlas](#fisher---filtered-chip-atlas)

[Quaternary - Tissue Corrected ChIP Atlas](#quaternary---tissue-corrected-chIP-atlas)

### Directional enrichment on Tissue corrected ChIP-network
This section outlines the basic usage of directional enrichment on tissue corrected ChIP-network. For directional enrichment, we use Ternary scoring statistic, a generalization of the Fisher's exact test that takes the ridection of regulation into consideration. The network dataset selected is tissue corrected ChIP Atlas for "all" tissues.  These interactions are high-quality and generalizable enough to work on a variety of datasets.  To begin with, the data is read in to a list of data frames.

(Corey: please keep it simple: read.table ... point to a specific name in the KB and DEG tables.)
```R
## This assumes that you have a folder that includes only the sample input at
## The path path/to/sample/input/
files <- list.files("path/to/sample/input/", "*.txt")
dges <- lapply(paste("path/to/sample/input/", files, sep=""), function(x) {
	read.table(x, header=T, sep="\t") } )

names <- strsplit(files, "\\.")
names(dges) <- lapply(names, function(x) {x[1]})
```
The next step is to get the tables of entries (ents) and relations (rels) in the network, tissue-corrected ChIP.  This can be done in one line as shown below.  The contents of the tissue-corrected ChIP folder are required to be at the path specified by path/to/tissue-corrected/ChIP.
```R
## Read in the ents and rels tables.  Here they are being returned by the function filterChIPAtlas with the parameter for annotated data set to true.
## This use of the function requires a path to the folder containing the
## annotated ents and rels files.
ChIPtissCorr <- filterChIPAtlas(NULL, NULL, NULL, cellLineType="all",
						writeToFile = FALSE,
						databaseDir="path/to/tissue-corrected/ChIP",
						tissueCorrect=TRUE)
```
We can then utilize the list processing functionality of CIE to process all three of these dataframes in one call.
```R
enrichmentSamp <- runCIE(NULL, NULL,
			      DGEs = dges,
			      methods = "Fisher", useFile=F,
			      ents=ChIPtissCorr$ChIPall.ents,
	       		      rels=ChIPtissCorr$ChIPall.rels,
			      hypTabs = "1")
```
These results can then be graphed with a similar one-line function call.  However, the graphing library must be manually loaded before use.
```R
library(rcytoscapejs)
createCytoGraph(enrichmentSamp, ChIPtissCorr$ChIPall.ents, 
				ChIPtissCorr$ChIPall.rels,
				dges)
```


### Advanced Analysis - CXCL12 v TGFB

### Load DGE data
The first step is to read in the DGE tables, they must have at least the columns mentioned in [input requirements], names not duplicated.  Here we do so with a list approach, creating a list of all the DGE files in the specified directory.  This is not necessary, but CIE will allow you to run the whole list of DGE files at once.  For the sake of brevity in the example output, that is not the process shown here.
```R
## Read in DGE tables.  Here they are tsv files in the directory ../ (one directory up).
files <- list.files("../", "edgeR.txt")
dges <- lapply(paste("../", files, sep=""), function(x) {
	read.table(x, header=T, sep="\t") } )

names <- strsplit(files, "\\.")
names(dges) <- lapply(names, function(x) {x[1]})
```

### Fisher - Filtered ChIP Atlas
Here we are using the fisher test with filtered ChIP Atlas.  Non-tissue corrected ChIP atlas does not have directionality.  This means that Quaternary would just be a more computationally expensive Fisher and Ternary would not work.
#### Preparing Network Files 
When using not tissue corrected ChIP Atlas, it is required that you provide at least two filtering parameters, distance and cutoff.  Here we have specified the cutoff as NA because we have set the cutoff type (cutoffType) to "auto".  We have also selected for cell lines from prostatic tissue with the parameter cellLineType.  The files required for this to run are available through our app [CIE](https://markov.math.umb.edu/app/cie) by clicking "Download Files".  You will need chip-atlas-1kb.rds, chip-atlas-5kb.rd, chip-atlas-10kb.rds.  You can also supply a data frame containing cell line names and metadata by downloading cellLines.rds.  This is required if you wish to filter by cell line information.

```R
## Read in the ents and rels tables.  Here they are being returned by the function filterChIPAtlas, whose
## requisite .rds files are in the directory path/to/ChIP/Atlas/files/
library(CIE)
ChIP1autoP <- filterChIPAtlas(1, NULL, "auto", cellLineType="prostate",
				writeToFile = FALSE, databaseDir="path/to/ChIP/Atlas/files/")
```
This returns a list of data frames which correspond to the ents and rels files for the network specified.  Because here we asked for filtered and not tissue corrected ChIP Atlas, the names of the data frames are filteredChIP.ents and filteredChIP.rels. The data frames may also be accessed by using the index 1 for ents and index 2 for rels.
<table class="image">
<caption align="bottom">From left to right: ents table, accessible through $filteredChIP.ents in this case or index 1 in general and rels table, accessible through $filteredChIP.rels in this case or index 2 in general</caption>
<tr><td>
<img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/entsRelsTable.jpg' width ="300">
</td>
<td>
</td>
<td>
<img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/relsTable.jpg' width="300">
</td>
</tr>
</table>

#### Enrichment

The next step is to run enrichment using the network and DGE data.  This can be accomplished using a function call like the one below.  The files mart_human_TFs.csv and BHLH_TFs.txt are used here to annotate the enrichment results.  These are optional and may be obtained through our web app, [CIE](https://markov.math.umb.edu/app/cie), under the "Download Files" tab.
```R
## Enrichment is then run, using Fisher (undirectional) enrichment as ChIP Atlas does not annotate direction of
## regulation.
enrichment1autoP <- runCIE(NULL, NULL,
						   DGEs = dges$cell_line_cxcl12_tgfb_evidence_edgeR,
						   methods = "Fisher", useFile=F,
						   useMart=TRUE,
						   useBHLH=TRUE,
						   martFN="path/to/mart/mart_human_TFs.csv",
						   BHLHFN="path/to/BHLH/BHLH_TFs.txt",
						   targetsOfInterest= c("COL1A1", "COL1A2"),
						   ents=ChIP1autoP$filteredChIP.ents,
						   rels=ChIP1autoP$filteredChIP.rels,
						   hypTabs = "1",
						   databaseDir="../../CIE/data/")
write.table(enrichment1autoP, "enrichment1autoPCXCL12vTGFB.tsv", quote=F,
			sep="\t", row.names=F)
```
Here we supply the optional parameters which annotate the regulators with a Boolean variable indicating whether or not they are a transcription factor or BHLH.  
This results in the enrichment table shown below

<table class="image">
<caption align="bottom">Enrichment results using filtered ChIP Atlas and CXCL12 v TGFB DGE data.</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/CXCL12vTGFBchip1autoPfishTable.jpg'></td></tr>
</table>

#### Graphing
From these results, we can create a graph of the regulator-target interactions  
The graph can be created with the following function call
```R
## A graph is then created of the top regulators, using the default graph generation settings
library(rcytoscapejs)
createCytoGraph(enrichment1autoP, ChIP1autoP$filteredChIP.ents, 
				data.frame(ChIP1autoP$filteredChIP.rels),
				dges$cell_line_cxcl12_tgfb_evidence_edgeR)
```
Which results in this graph
<table class="image">
<caption align="bottom">Graph regulator-target interactions using filtered ChIP Atlas and CXCL12 v TGFB DGE data</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/CXCL12vTGFBchip1autoPfish.jpg'></td></tr>
</table>

#### Pathway Enrichment
Pathway enrichment is similarly simple, requiring one line.  This returns the default number of pathways, which is 10.  Here we are using the top ten regulators.  Pathway enrichment is facilitated through [Reactome](https://reactome.org/)
```R
pathEnr1autoP  <- pathwayEnrichment(enrichment1autoP$name[1:10])
```
This will result in a table that looks like the following.
<table class="image">
<caption align="bottom">Pathway enrichment on top regulators from analysis using filtered ChIP Atlas and CXCL12 v TGFB DGE data</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/pathEnr1autoP.jpg'></td></tr>
</table>

### Quaternary - Tissue Corrected ChIP Atlas
#### Preparing Network Files 
When using tissue corrected ChIP Atlas, you only need to provide one filtering parameter, cellLineType.  This must be one of a limited number of choices.  These are: all, bladder, breast, cervix, colon, eso_gas, eso_muc, eso_mus, kidney, liver, lung, prostate, salivary, stomach, thyroid, or uterus.  Here we will be using "all".  You must supply a path to the folder annoChIP, available through the Download Files tab on the [CIE app](https://markov.math.umb.edu/app/cie).
```R
## Read in the ents and rels tables.  Here they are being returned by the function filterChIPAtlas with the parameter for annotated data set to true.
## This use of the function requires a path to the folder containing the
## annotated ents and rels files.
ChIPanno <- filterChIPAtlas(NULL, NULL, NULL, cellLineType="all",
							writeToFile = FALSE,
							databaseDir="path/to/annoChIP/",
							tissueCorrect=TRUE)
```
This returns a list of data frames which correspond to the ents and rels files for the network specified.  Because here we asked for tissue corrected and not filtered ChIP Atlas, the names of the data frames are allChIP.ents and allChIP.rels. Had we asked for a different tissue "all" would have been replaced by that tissue (ex "stomachChIP.ents").  The data frames may also be accessed by using the index 1 for ents and index 2 for rels.

<table class="image">
<caption align="bottom">From left to right: ents table, accessible through $allChIP.ents in this case or index 1 in general and rels table, accessible through $allChIP.rels in this case or index 2 in general</caption>
<tr><td>
<img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/allChIPents.jpg' width ="300">
</td>
<td>
</td>
<td>
<img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/allChIPrels.jpg' width="300">
</td>
</tr>
</table>

#### Enrichment
Since the tissue corrected version of ChIP Atlas is directional, the Quaternary test may be used.  If the tissue type "all" is selected, Ternary will also work as this network is completely signed.  The process is fairly similar to that for filtered ChIP Atlas. The files mart_human_TFs.csv, BHLH_TFs.txt, and relsForTarg.rds are used here to annotate the enrichment results.  These are optional and may be obtained through our web app, [CIE](https://markov.math.umb.edu/app/cie), under the "Download Files" tab.
```R
## Running enrichment using Quaternary enrichment since tissue corrected ChIP Atlas has 
## directionality
enrichmentAnno <- runCIE(NULL, NULL,
						 DGEs = dges$cell_line_cxcl12_tgfb_evidence_edgeR,
						 methods = "Quaternary", useFile=F,
						 useMart=TRUE,
						 useBHLH=TRUE,
						 martFN="../../CIE/data/mart_human_TFs.csv",
						 BHLHFN="../../CIE/data/BHLH_TFs.txt",
						 targetsOfInterest= c("COL1A1", "COL1A2"),
						 ents=ChIPanno$ChIPall.ents,
						 rels=ChIPanno$ChIPall.rels,
						 hypTabs = "1",
						 databaseDir="../../CIE/data/")
```
Here we have asked for the same Boolean columns as in the Fisher analysis and have added a third. This column indicates whether the regulator targets COL1A1 or COL1A2.  The resulting table is shown below.
<table class="image">
<caption align="bottom">Enrichment results using tissue corrected ChIP Atlas and CXCL12 v TGFB DGE data.</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/CXCL12vsTGFBannoQuatTable.jpg'></td></tr>
</table>


#### Graphing
From these results, we can create a graph of the regulator-target interactions  
The graph can be created with the following function call
```R
## A graph is then created of the top regulators, using the default graph generation settings
library(rcytoscapejs)
createCytoGraph(enrichmentAnno, ChIPanno$ChIPall.ents, 
				ChIPanno$ChIPall.rels,
				dges$cell_line_cxcl12_tgfb_evidence_edgeR)
```
Which results in this graph
<table class="image">
<caption align="bottom">Graph regulator-target interactions using filtered ChIP Atlas and CXCL12 v TGFB DGE data</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/CXCL12vsTGFBannoQuat.jpg'></td></tr>
</table>

#### Pathway Enrichment
Pathway enrichment is similarly simple, requiring one line.  This returns the default number of pathways, which is 10.  Here we are using the top ten regulators.  Pathway enrichment is facilitated through [Reactome](https://reactome.org/)
```R
pathEnrAnno  <- pathwayEnrichment(enrichmentAnno$name[1:10])
```
This will result in a table that looks like the following.
<table class="image">
<caption align="bottom">Pathway enrichment on top regulators from analysis using tissue corrected ChIP Atlas and CXCL12 v TGFB DGE data</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/pathEnrAnno.jpg'></td></tr>
</table>