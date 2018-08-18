## Table of Contents
[Information on Existing Preprocessed Data](#Information-on-Existing-Preprocessed-Data)  
  
[Pointers for Gathering and Preprocessing Data for other Conditions](#Pointers-for-Gathering-and-Preprocessing-Data-for-other-Conditions)

## Information on Existing Preprocessed Data 

#### The Intraction Types that we are considering in this pipeline: 

1. Transcriptional Regulatory Interactions, such as TF-gene interactions
1. Post-Transcriptional Regulatory interactions, such a micro-RNA, Transcript Interactions
1. Protein-Protein interactions

####   First step
 Extracting high-confidence interaction from experimental interaction sources

*  TF-Gene interactions from CHIP-Seq experiments(CHIP Atlas)
*  Curated TF-Gene, or Protein-Protein interactions from TRED, STRINGDB

Each extracted dataset should have two tab delimited text files, one including information on the nodes in the network (entities) and the other information on edges (relationships) between the nodes.These files are called KB.ents and KB.rels, each with 4 mandatory columns. 

  * KB.etns

    * uid: an integer, a unique identifier for each node

    * name: HGNC symbol of the entity

    * id: Entrez id of the entity

    * type: Biotype, one of the Protein, mRNA, Compound, Drug, etc.

  * KB.rels 
    * uid: Unique integer identifier of the interaction (edge)
    * srcuid: uid of the source node (must match the uid in entity file)
    * trguid: uid of the target node (must match the uid in entity file) 
    * type: Type of interaction (one of increase, for up regulation, decrease, for down regulation, and Conflict for missing or conflicting information)

There is an R code available on this repository called parseKB.R that parses each database and creates the rels and ents file. STRING, TRED and CHIP-seq databases have been already parsed. So You can use the KB.ents and KB.rels files available on the data folder. 


##### Using CHIP atlas parsed files. 
###### you can replace CHIP database with other parsed networks such as TRED, STRING and etc. 
```r
ents.file.CHIP <- '/path/to/ents.CHIP/'
rels.file.CHIP <- '/path/to/rels.CHIP/'

ents.TRED <- read.table(ents.file.TRED, sep = "\t", header = TRUE, stringAsFActors = FALSE)
rels.TRED <- read.table(rels.file.TRED, sep = "\t", header = TRUE, stringAsFActors = FALSE)
```
###### Take a look at part of CHIP.ents and CHIP.rels as examples.

<table class="image">
<caption align="bottom">CHIP.ents</caption>
<tr><td><img src='https://github.com/umbibio/CIE/blob/master/inst/images/chip.ents.jpg' width="250"></td></tr>
</table>

<table class="image">
<caption align="bottom">CHIP.rels</caption>
<tr><td><img src="https://github.com/umbibio/CIE/blob/master/inst/images/chip.rels.jpg" width="250"></td></tr>
</table>


#### Second step

Obtaining more information about Transcription Factors from Human Genome Annotation(mart_human_TFs) and BHLH Transcription Factor(BHLH_TFS) and add those information to the ents file.

```r
hs.TSs <- read.csv('/path/to/mart_human_TFs.csv')
bHLH.TFs <- read.table('/path/to/BHLH_TFs.txt', sep = '\t', header = T, stringsAsFactors = F)

ents.CHIP <- ents.CHIP %>% mutate(isTF = name %in% hs.TSs$HGNC.symbol)
ents.CHIP <- ents.CHIP %>% mutate(isTF = name %in% hs.TSs$HGNC.symbol)
```

<table class="image">
<caption align="bottom">CHIP.ents</caption>
<tr><td><img src="https://github.com/umbibio/CIE/blob/master/inst/images/chip_tf.jpg" width="300"></td></tr>
</table>

## Pointers for Gathering and Preprocessing Data for other Conditions

### ChIP Atlas
There are two functions and one shell script that are needed to fetch and transmute raw ChIP Atlas data into the datatype required by CIE.  To get the data from ChIP Atlas, you can use the following shell script, located in [CIE/inst/dataPreProcessing/shell-scripts/ChIP-Atlas](https://github.com/umbibio/CIE/blob/master/inst/dataPreProcessing/shell-scripts/ChIP-Atlas/command.txt).  