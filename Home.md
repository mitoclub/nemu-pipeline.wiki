# What is NeMu-pipeline?

The NeMu-pipeline is developed using Nextflow and consists of multiple sequential steps that execute various programs and custom scripts written in bash, python, perl, and R programming languages. The pipeline's main purpose is to extract mutation spectrum and estimate its neutrality by simulating the evolutionary process.

The pipeline can be executed in various modes. It can take as input either a single protein sequence, that will be used in homologous nucleotide sequences search by tblastn (only available for mitochondrial genes), or a fasta file containing nucleotide sequences of homologous protein coding genes. Regardless of the input, the pipeline will align the nucleotide sequences, build a tree, and reconstruct ancestral states. Next, the pipeline will collect distinct single base substitutions from the tree, aggregate them, and calculate the mutation spectrum. Finally, there is an optional step in the pipeline that performs a neutral evolution simulation using the reconstructed tree and a 12-component synonymous spectrum. This step estimates the neutrality of the reconstructed spectrum.

TODO add link to the paper

## Web interface

To run the pipeline in interactive mode, users should utilize our [web page](https://nemu-pipeline.streamlit.app/). The interface can be accessed through the following link:

![Login](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/interface.png)

## Results page

Once the pipeline execution is complete, the user can open the results page, which provides the option to download the results within 2 days. Additionally, if the user has specified an email address, they will receive a notification with the output archive file attached.

Output files located in different directories inside output.zip: log files in the **logs** directory, tables with mutations and spectra in the **tables** directory etc.

![Login](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/output.png)

## Example output mutation spectra barplots

<img src="https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/ms12syn.png" width="300"/>

<img src="https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/ms192syn.png" width="600"/>

<br><br>
If you want run NeMu-pipeline on many query sequences you can check [Advanced Usage](https://github.com/mitoclub/nemu-pipeline/wiki/Advanced_Usage) section in this wiki.
