# **CIE**: Causal Inference and Directional Enrichment Methods on Biological Networks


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