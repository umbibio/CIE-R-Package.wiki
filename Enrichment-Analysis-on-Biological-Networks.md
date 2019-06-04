## Table of Contents  
[Inference Methods Used](#inference-methods)  
  
[Experimental Case Study](#experimental-case-study)  

## Inference Methods
 * Undirectional Enrichment Analysis using **[Fisher exact test](https://en.wikipedia.org/wiki/Fisher%27s_exact_test)** method

 * Directional Enrichment analysis using **[Quaternary](https://bioconductor.org/packages/release/bioc/html/QuaternaryProd.html)** method 

### Experimental Case Study 

To run CIE on data from your own experiment, you need the differential gene expression (DGE) table resulting from an RNA-seq pipeline analysis of your raw RNA-seq data.  Our pipeline expects this table to have a specific format, which should be roughly like the following snapshot of our data.  Your column names don't need to be exactly the same, but the columns themselves should be some form of Entrez id,  p-value, and fold change.
<table class="image">
<caption align="bottom">DGEs</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/CXCL12.vs.TGFb.jpg' width="250"></td></tr>
</table>

When the DGE table is processed, it is filtered using the parameters provided in the call to runCIE().  Only genes which are significantly deferentially expressed based on the provided criteria and exist in the database requested will be used in calculating enrichment.
The code below shows an example usage of this package on data collected from prostatic cell lines.
```r
## Read in DGE tables.  Here they are tsv files in the directory ../.  
files <- list.files("../", "edgeR.txt")
dges <- lapply(paste("../", files, sep=""), function(x) {
    read.table(x, header=T, sep="\t") } )

names <- strsplit(files, "\\.")
names(dges) <- lapply(names, function(x) {x[1]})

## Read in the ents and rels tables.  Here they are being returned by the function filterChIPAtlas, whose
## requisite .rds files are in the directory "../"
ChIP1autoP <- filterChIPAtlas(1, NULL, "auto", cellLineType="prostate",
                              writeToFile = FALSE, databaseDir="../CIEdraft/")
## Enrichment is then run, using Fisher (undirectional) enrichment as ChIP Atlas does not annotate direction of
## regulation.
enrichment1autoP <- runCIE(NULL, NULL, DGEs = dges,
                           methods = "Fisher", useFile=F,
                           useMart=TRUE,
                           useBHLH=TRUE,
                           martFN="../CIE/data/mart_human_TFs.csv",
                           BHLHFN="../CIE/data/BHLH_TFs.txt",
                           targetsOfInterest= c("COL1A1", "COL1A2"),
                           ents=ChIP1autoP$filteredChIP.ents,
                           rels=ChIP1autoP$filteredChIP.rels,
                           hypTabs = "1",
                           databaseDir="../CIE/data/")

## A graph is then created of the top regulators, using the default graph generation settings
createCytoGraph(enrichment1autoP, ChIP1autoP$filteredChIP.ents, 
                data.frame(ChIP1autoP$filteredChIP.rels), dges)

 
```
Before enrichment can commence, the DGE files must be filtered as stated previously.  After this is complete, you will see a message indicating how many genes have been removed.  It will look like the one shown below.

```
"1283 evidence removed!"
```
The DGE data will now be filtered and look like the table below.

<table class="image">
<caption align="bottom">Filtered DEGs</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/processDEGs.table.jpg' width="150"></td></tr>
</table>

After the DGEs have been filtered and additional information has been added to the ents and rels tables (such as whether they target a specific gene or are human transcription factors, as in the example call), enrichment can commence.  In this case, we are using Fisher as Quaternary is a more computationally expensive Fisher on data which does not indicate the direction of regulation.  Enrichment would also be a good choice.  If we were using a database which annotates the direction of regulation such as TRRUST or STRINGdb, Quaternary would be a good choice as it combines directional enrichment with unidirectional enrichment.  Ternary only works if all of your data has a noted direction of regulation.  As most databases have entries marked as "conflict" (meaning there is conflicting evidence), Ternary will fail.  However, if you should have a database which is all directional and not annotated as conflict, Ternary is a lighter alternative to Quaternary.

While enrichment is running you will see a progress bar for each DGE table you asked it to process.  Once complete, you may graph the data or look up pathways with Reactome (not shown here).  For more information, please read our package documentation.
