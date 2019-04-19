## Table of Contents
[Information on Existing Preprocessed Data](#information-on-existing-preprocessed-data)  
  
[Pointers for Gathering and Preprocessing Data for other Conditions](#pointers-for-gathering-and-preprocessing-data-for-other-conditions)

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

  * KB.ents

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

ents.ChIP <- read.table(ents.file.ChIP, sep = "\t", header = TRUE, stringAsFActors = FALSE)
rels.ChIP <- read.table(rels.file.ChIP, sep = "\t", header = TRUE, stringAsFActors = FALSE)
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
There are at least one function and one shell script that are needed to fetch and transmute raw ChIP Atlas data into the datatype required by CIE.  To get the data from ChIP Atlas, you can use the following shell script, located in [CIE/inst/dataPreProcessing/shell-scripts/ChIP-Atlas](https://github.com/umbibio/CIE/blob/master/inst/dataPreProcessing/shell-scripts/ChIP-Atlas/command.txt).  It relies on a list of antigens, which we provide for the human portion of ChIP Atlas in the same folder. To review other genomes and the download options available for them, you can visit the index page [here](http://dbarchive.biosciencedbc.jp/kyushu-u/).  Overall, you just need a simple shell script to download all the tables.   
Once you have done this, you can process the ChIP Atlas data for use in one of two ways.  The first of these is to process it so it can be filtered by our filtering function.  The second of these is to process the entire database directly to .ents and .rels tables, which is not recommended for large subsets of the database.  
  
[Jump to Process to Filter Later](#processing-to-filter-later)  
[Jump to Process Without Filtering](#processing-without-filtering)  
### Processing to Filter Later
To get started, you will need to source the file parseKBs.R, which is located in inst/data
To process the data to filter later, execute the following command after installing and loading CIE in your R environment.  
```r
chip-atlas <- parseChIP("path/to/tsv/files/", processToFilterLater=TRUE)
```  
Please note, if you are using a genome whose structure does not have the regulator name in the title of the table, you will have to modify the source code.  The end result should be a list of data frames, each with the following features:
* Each table depicts interactions with a unique regulator
* The first column is the name of the regulator, repeated
* The remaining columns are:
 * The name of the target
 * The average binding score across experiments for that target
 * The remaining variable number of columns should be the experiment-specific binding scores for each target, where each column contains a unique experiment.  
  
Once this has been done, you can write your new chip-atlas file with an appropriately named .rds file.  Current functions expect the file to be named chip-atlas-*kb.rds where * is one of 1, 5, or 10.  If you need a different file name, you can change the line of filterChIPAtlas where the .rds file is read in to accommodation this.  Below is an example of how you could save and use the code if the tables you pulled are the targets where binding occurred within 1kb of the TSS.   
```r
saveRDS(chip-atlas, "chip-atlas-1kb.rds")
```
You could then use this file with filterChIPAtlas without modification  
```r
entsRels <- filterChIPAtlas(1, NA, "auto", databaseDir="path/to/directory/where/you/saved/the/rds")
```  
### Processing Without Filtering
To generate .ents and .rels tables from the entire set of downloaded files from ChIP Atlas without filtering you can run the following commands in an R environment which has CIE installed and loaded.
```r
entsRels <- parseChIP(/path/to/downloaded/raw/data/)
ents <- entsRels$ents
rels <- entsRels$rels
```
For more information on these functions, please review the package documentation.