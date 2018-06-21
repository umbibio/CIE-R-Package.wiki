
# **CIE**: Causal Inference and Directional and Unidirectional Enrichment analysis on Biological Networks

👍 Introduction 

## Network Assembly 

### Construction of a knowledgable KB of Bimolecular Interaction 

#### The Intraction Types that we are considering in this pipeline: 

1. Transcriptional Regulatory Interactions, such as TF-gene interactions
1. Post-Transcriptional Regulatory interactions, such a micro-RNA, Transcript Interactions
1. Protein-Protein interactions

####   First step
 Extracting high-confidence interaction from experimental interaction sources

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
<tr><td><img src='https://github.com/umbibio/CIE/blob/master/images/chip.ents.jpg' width="250"></td></tr>
</table>

<table class="image">
<caption align="bottom">CHIP.rels</caption>
<tr><td><img src="https://github.com/umbibio/CIE/blob/master/images/chip.rels.jpg" width="250"></td></tr>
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
<tr><td><img src="https://github.com/umbibio/CIE/blob/master/images/chip_tf.jpg" width="300"></td></tr>
</table>



## Enrichment Analysis on Biology Networks

## Inference Method
 * Undirectional Enrichment Analysis using **[Fisher exact test](https://en.wikipedia.org/wiki/Fisher%27s_exact_test)** method

 * Directional Enrichment analysis using **[Quaternary](https://bioconductor.org/packages/release/bioc/html/QuaternaryProd.html)** method 

### Experimental Case Study 

In order to do the [enrichment](https://en.wikipedia.org/wiki/Gene_set_enrichment_analysis) analysis you need to obtain sets of genes that are differentially expressed(DEGs) in a specific experimental study. You can obtain those genes using different pipelines containing necessary steps which process a large set of raw sequencing reads and create lists of gene transcripts, expression levels, and differentially expressed genes. 

Once you have the list of Differentially expressed genes in the following format, you can call processDEGs function to filter genes based on specific cutoffs for p-value and log fold change(FC) to keep the statistically significant genes.

<table class="image">
<caption align="bottom">DEGs</caption>
<tr><td><img src='https://github.com/umbibio/CIE/blob/master/images/CXCL12.vs.TGFb.jpg' width="250"></td></tr>
</table>

This processDEGs function maps the entrez ids to the corresponding ids in ents file obtained from CHIP-seq DB and extract the uid of the significant genes, while evaluating the fold change values. It adds either 1 or -1 to val column for the cases that Foldchange is positive or negative. Positive Fold Change represents  up-regulation in gene expression level, where negative Fold change represents down-regulation. 

```r
DEGs.CHIP.e <- processDEGs(your_DEG_list, ents.CHIP, rels.CHIP, p.thresh = 0.05, fc.thresh = log(1.5))
```
It Also prints out how many evidences have been removed through this process. 

here is an example.

```
"1283 evidence removed!"
```

<table class="image">
<caption align="bottom">Filtered DEGs</caption>
<tr><td><img src='https://github.com/umbibio/CIE/blob/master/images/processDEGs.table.jpg' width="150"></td></tr>
</table>

At this point you can do enrichment analysis with the method of your interest either Un-directional(Fisher method) or directional(Quaternary method). 

generateHypTabs function does this analysis and you just need to pass ent and rels of database, your lis of significant DEGs and the method of enrichment as argument of the function. 
```r
# fisher test
DEGs.CHIP.fisher <- generateHypTabs(ents.CHIP, rels.CHIP, your_DEG_list, verbose=T, method = "Fisher"
DEGs.CHIP.fisher <- DEGs.CHIP.fisher %>% arrange(pval)
```

👍 importing CT.fChIP.fisher.tsv 

```r
# Quaternary test
DEGs.CHIP.quaternary <- generateHypTabs(ents.CHIP, rels.CHIP, your_DEG_list, verbose=T, method = "Quaternary"
DEGs.CHIP.quaternary <- DEGs.CHIP.quaternary %>% arrange(pval.down)
```

👍 importing CT.fChIP.quaternary.tsv
