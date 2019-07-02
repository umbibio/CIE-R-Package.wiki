
#  **CIE**: Causal Inference Engine: Directional Enrichment Analysis on Biological Networks

## Introduction
This page provide details instructions on running active regulator inference analysis using the CIE R-package.

## Table of Contents
[Input Requirements](#Input-Requirements)

[Graphing Legend](#Graphing-Legend)

[Additional Information](#Additional-Information)

## Input Requirements
There are a variety of optional parameters for CIE.  To explore these, type ?runCIE in an R console where the CIE package is loaded.  This provides a brief overview of the minimum requirements to get you started.
1. DGEs, a data frame of list of data frames containing differential gene expression data with at least the following three case-insensitive named columns.
   - Entrez id as: id, entr, or Entrez
   - p-value as:qval, q.val, q-val, q-val, P-value, P.value, pvalue, pval,  or Pval
   - Fold Change as: FC, fold, FoldChange
2. databaseType and databaseDir, corresponding to the name and files for one of our supported networks,  or ents and rels data frames.
3. method, one of Fisher, Quaternary, or Ternary.

## Graphing Legend
Rcytoscapejs, the package we use to display graphs, does not support legends.  For your convenience, it is provided below.
<table class="image">
<caption align="bottom">Legend of default colors used</caption>
<tr><td><img src='https://github.com/umbibio/CIE-R-Package/blob/master/inst/images/legend.jpg'></td></tr>
</table>

## Additional Information

### [Custom Networks](https://github.com/umbibio/CIE-R-Package/wiki/Custom-Networks)
Information on what is required of a network for this package.  Helpful if you wish to customize the networks available.

### [Example Analysis](https://github.com/umbibio/CIE-R-Package/wiki/Example-Analysis)
A example analysis using one of the sample inputs available through our app. 
