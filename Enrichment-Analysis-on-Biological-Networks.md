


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
