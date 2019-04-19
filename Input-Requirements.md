## Table of Contents
[DGE table](#DGEs)

[Database](#Database)

[Method](#Method)

## Parameters required for CIE
1. **DGEs**, a table of differentially expressed genes
2. **databaseType** and a valid directory (**databaseDir**) to the location of those files or **ents** and **rels** as dataframes provided from the environment
3. **method** of enrichment


## DGEs
DGE tables must be formatted so that genes are rows and columns are information categories.  CIE requires three columns: Entrez id, p-value, and fold change.  These can be in any order, and other columns may be present so long as names are not duplicated or on the list below.
### List of alternative column names (case insensitive)
entrez id: id, entr, or Entrez 
p-value: qval, q.val, q-val, q-val, P-value, P.value, pvalue, pval, Pval
fold change: FC, fold, FoldChange

## Database
To read the ents and rels files from file, go to our website and click Download files.  Some browsers require you to zoom out to see this button.  Use the drop-down menu there to select the .ents and .rels files you wish to use.  Shortly, a the download of a zip file with the tables you requested will begin downloading.  Once downloaded and decompressed, these files can be used with CIE.  Set **databaseDir** to the directory containing the files and **databaseType** to the appropriate database name.
You can also read ents and rels tables from file into your environment, or have them returned by the function filterChIPAtlas.  In this case, you can set **useFile** to FALSE and provide these ents and rels tables with the respective parameters **ents** and **rels**.  Setting useFile to FALSE does not prohibit the loading of supplementary information from file, such as the mart list of human transcription factors.

## Method
One of Fisher, Quaternary, or Ternary.  Running Quaternary on unsigned networks (such as TRED, or non-tissue corrected ChIP Atlas) amounts to the same as Fisher, but will take more time.  Ternary will not work unsigned interactions and as such works best on completely signed files, such as the All tables for tissue corrected ChIP Atlas.