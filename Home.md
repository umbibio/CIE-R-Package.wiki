# **CIE**: Causal Inference and Directional Enrichment Methods on Biological Networks

?????👍 Introduction to the pipeline 

## Network Assembly 

#### Construction of a knowledgable KB of Bimolecular Interaction 

#### Intraction Types: 

1. Transcriptional Regulatory Interactions, such as TF-gene interactions
1. Post-Transcriptional Regulatory interactions, such a micro-RNA, Transcript Interactions, or Phosphorylation
1. Signaling
1. Protein-Protein interactions

##### First step: Combining high-confidence interaction from experimental interaction sources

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

👍?????We should put the final networks on the GitHub but not intermediate files and turn off revision control on large data files

In order to obtain the KB files you need to load functions available in parseKB.R and write the output of runParseKBs.R into a specific directory on your local machine. Once the databases are parsed we can use the KB.ents and KB.rels files as reference networks to do next analysis.

See STRING.ents and STRING.rels as examples.


## Inference Method
 * Undirectional Enrichment Analysis using **[Fisher exact test](https://en.wikipedia.org/wiki/Fisher%27s_exact_test)** method



 * Directional Enrichment analysis using **[Quaternary](https://bioconductor.org/packages/release/bioc/html/QuaternaryProd.html)** method 