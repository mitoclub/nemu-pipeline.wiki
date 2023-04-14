## NeMu-pipeline scheme

![pipeline](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/pipeline.png)

General scheme of the NeMu pipeline. <br>
The **green** color in the diagram indicates the stages that require the researcher's control, for example:

1. the choice of the nearest outgroup sometimes cannot be made automatically due to the possibility of convergent evolution;
2. the reconstruction of the phylogenetic tree using the maximum likelihood method requires the selection of the optimal Markov model for the evolution of protein-coding genes, often the automatic choice of Markov models is difficult, for example, due to intra-protein interactions (doi: 10.1093/molbev/msaa075; 10.1186/s12862-019-1358-7; 10.1093 /molbev/msz122;10.1093/sysbio/syw121);
3. the selecting out individual branches / subtrees of an ingroup (analyzed data set) is often associated with a dilemma in identifying the nature of the accelerated evolution of sequences (sequencing errors or real data);
4. the reconstruction of the probability vectors of ancestral states at each position of the multiple alignment and on each internal branch of the phylogenetic tree can be complicated by sequence alignment inaccuracies (doi: 10.1093/gbe/evaa164; 10.1093/molbev/msy055), instability of the topology of the phylogenetic tree (doi: 10.1093/ molbev/msq081), as well as non-optimality in the choice of Markov models of evolution for the reconstruction of ancestors (doi: 10.1093/molbev/msac144; 10.1534/genetics.115.177386; 10.1093/sysbio/syac007).

Checkpoints of NeMu pipeline, which require the participation of the researcher, are highlighted in red in the diagram: 1) a minimum number of sequences for the reconstruction of a stable phylogeny; 2) minimum number of terminal branches in an ingroup; 3) statistical difference between the lengths of ingroup branches and the length of outgroup branches (no errors in automatic tree re-rooting); 4) applicability of the time-reversible Markov model of sequence evolution for constructing ancestral sequences (doi: 10.1093/sysbio/syac007; 10.1093/sysbio/syab010). A separate checkpoint, assigned entirely to the user, is to check the orthology of the analyzed sequences of protein-coding genes, if the user submits his own alignment of protein-coding genes to the pipeline (doi: 10.1093/nar/gkac330; 10.1093/nar/gkaa308; https://orthology.benchmarkservice.org/proxy/).

Our [paper](https://example.com) contains detailed description.
