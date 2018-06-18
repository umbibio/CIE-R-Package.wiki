# **CIE**: Causal Inference and Directional and Unidirectional Enrichment Methods on Biological Networks

👍 Introduction 

## Network Assembly 

#### Construction of a knowledgable KB of Bimolecular Interaction 

#### Intraction Types: 

1. Transcriptional Regulatory Interactions, such as TF-gene interactions
1. Post-Transcriptional Regulatory interactions, such a micro-RNA, Transcript Interactions
1. Protein-Protein interactions

##### First step: Extracting high-confidence interaction from experimental interaction sources

*  TF-Gene interactions from CHIP-Seq experiments(CHIP Atlas)
*  Curated TF-Gene, or Protein-Protein interactions from TRED, STRINGDB

Each created KB should have two tab delimited text files, one including information on the nodes in the network (entities) and the other information on edges (relationships) between the nodes.These files are called KB.ents and KB.rels, each with 4 mandatory columns. 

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

There is an R code available to this repository called parseKB.R that parse each data base and create the rels and ents file. STRING, TRED and CHIP-seq databases have been already parsed. So You can use the KB.ents and KB.rels files which are available on the data folder. 

Take a look at part of STRING.ents and STRING.rels as examples.

<img src="https://github.com/umbibio/CIE/blob/master/pictures/chip.ents.jpg" width="200">
<img src="https://github.com/umbibio/CIE/blob/master/pictures/chip.rels.jpg" width="200">


#### Using CHIP atlas parsed files. 
###### you can replace CHIP database with other parsed networks such as TRED, STRING and etc. 
```
ents.file.CHIP <- '/path/to/ents.CHIP/'
rels.file.CHIP <- '/path/to/rels.CHIP/'

ents.TRED <- read.table(ents.file.TRED, sep = "\t", header = TRUE, stringAsFActors = FALSE)
rels.TRED <- read.table(rels.file.TRED, sep = "\t", header = TRUE, stringAsFActors = FALSE)
```

#### Obtaining more information about Transcription Factors from Human Genome Annotation(mart_human_TFs) and BHLH Transcription Factor(BHLH_TFS )

## Inference Method
 * Undirectional Enrichment Analysis using **[Fisher exact test](https://en.wikipedia.org/wiki/Fisher%27s_exact_test)** method



 * Directional Enrichment analysis using **[Quaternary](https://bioconductor.org/packages/release/bioc/html/QuaternaryProd.html)** method 