# What is NeMu-pipeline?

The NeMu-pipeline is developed using Nextflow and consists of multiple sequential steps that execute various programs and custom scripts written in bash, python, perl, and R programming languages. The pipeline's main purpose is to extract mutational spectrum and estimate its neutrality by simulating the evolutionary process.

The pipeline can be executed in various modes. It can take as input either a single protein sequence, that will be used in homologous nucleotide sequences search by tblastn (available only for mitochondrial genes), or a fasta file containing nucleotide sequences of homologous protein coding genes. Regardless of the input, the pipeline will align the nucleotide sequences, build a phylogenetic tree, and reconstruct ancestral states. Next, the pipeline will collect distinct single base substitutions from the tree, aggregate them, and calculate the mutation spectrum. Finally, there is an optional step in the pipeline that performs a neutral evolution simulation using the reconstructed tree and a 12-component synonymous spectrum. This step estimates the neutrality of the reconstructed spectrum.

## Publication details

NeMu: A Comprehensive Pipeline for Accurate Reconstruction of Neutral Mutation Spectra from Evolutionary Data Bogdan Efimenko, Konstantin Popadin, Konstantin Gunbin bioRxiv 2023.12.13.571433; doi: https://doi.org/10.1101/2023.12.13.571433

## Web interface

To run the pipeline in interactive mode, users should utilize our [web page](https://nemu-pipeline.streamlit.app/). The interface can be accessed through the following link:

![Login](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/interface.png)

## Output page

[Example output page](https://nemu-pipeline.streamlit.app/output?job_id=example)

Once the pipeline execution is complete, the user can open the output page, which provides the option to observe reconstructed mutational spectrum and download the results within 7 days. Additionally, if the user specified an email address, he will receive a notification with the output archive file attached.

<img src="https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/output.png" width="500"/>

### Output archive content

Output files located in different subdirectories of output.zip:

```txt
.
├── IQTREE
│   ├── anc.rate                            # Site rates categories for an alignment
│   ├── iqtree_anc_tree.nwk                 # Final phylogenetic tree
│   └── iqtree_shrinked.branches            # Tree branch lenghts
├── logs
│   ├── char_numbers.log                    # Character composition of input sequence (used in query QC)
│   ├── report.blast                        # Tblastn output during orthologs search
│   ├── iqtree.log                          # IQ-TREE logs during phylogenetic tree inference
│   ├── iqtree_report.log                   # IQ-TREE report during phylogenetic tree inference
│   ├── iqtree_treeshrink.log               # TreeShrink logs
│   ├── iqtree_pruned_nodes.log             # Nodes pruned from tree by TreeShrink
│   ├── iqtree_anc.log                      # IQ-TREE logs during ancestral reconstrution
│   ├── iqtree_anc_report.log               # IQ-TREE report during ancestral reconstrution
│   └── iqtree_mut_extraction.log           # Logs during mutation extraction process
├── mutspec_images
│   ├── ms12syn_iqtree.pdf                  # Barplot with  12-component spectrum on synonymous mutations
│   └── ms192syn_iqtree.pdf                 # Barplot with 192-component spectrum on synonymous mutations
├── mutspec_tables
│   ├── expected_freqs.tsv                  # Frequencies of substitutions for each tree node genome
│   ├── mean_expexted_mutations_iqtree.tsv  # Averaged frequencies of substitutions for entire tree
│   ├── ms12syn_iqtree.tsv                  # table with 12-component spectrum on synonymous mutations
│   ├── ms192syn_iqtree.tsv                 # table with 192-component spectrum on synonymous mutations
│   └── observed_mutations_iqtree.tsv       # Recontructed mutations
└── sequences
    ├── seqs_unique.fasta                   # Filtered orthologous sequences
    ├── alignment_checked.fasta             # Verified multiple sequence alignment
    ├── headers_mapping.txt                 # Encoded headers of sequences
    └── species_mapping.txt                 # Encoded headers of sequences (v2 for different version of pipeline)
```

### Main result - mutational spectrum

Reconstructed mutational spectrum for single species, genus, family or order can be used for mutation processes classification through mutation signatures extraction and natural selection estimation. Comparing different mutational spectra researcher can observe different patterns of evolution.

### Example output mutation spectra barplots

<img src="https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/ms12syn.png" width="300"/>

<img src="https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/ms192syn.png" width="600"/>

<br><br>
If you want run NeMu-pipeline on many query sequences you can check [Advanced Usage](https://github.com/mitoclub/nemu-pipeline/wiki/Advanced-Usage) section in this wiki.
