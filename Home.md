# Construction of a knowledgable KB of Bimolecular Interaction 

## Intraction Types: 
1. transcriptional regulatory interactions, such as TF-gene interactions
1. post-transcriptional regulatory interactions, such a micro-RNA, transcript interactions, or phosphorylation
1. Signaling
1. protein-protein interactions

## First step: Combining high-confidence interaction from experimental interaction sources: 

1. TF-Gene interactions from CHIP-Seq experiments(CHIP Atlas)
2. Curated TF-Gene, or Protein-Protein interactions from TRED, STRINGDB
#

Each created KB should have two tab delimited text files, one including information on the nodes in the network (entities) and the other information on edges (relationships) between the nodes. We call these files:

  * KB.etns with 4 mandatory columns

    * uid: an integer, a unique identifier for the node. 

    * name: HGNC symbol of the entity

    * id: Entrez id of the entity

    * type: Biotype, one of the Protein, mRNA, Compound, Drug, etc.
 