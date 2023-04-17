## Advanced usage

To run pipeline simultaneously on many genes, user may use linux console.

## Dependencies

1. Linux (Ubuntu. Mint, etc.)
2. Nextflow 22.10.7.5853+
3. Singularity
4. Singularity image with all dependensies

## Preparation to run

1. Access pipeline file and config:

```bash
git clone https://github.com/mitoclub/nemu-pipeline.git

```

2. Build or download singularity container

    - Download pipeline image using [link](https://github.com/mitoclub/nemu-pipeline) TODO (~2Gb)
    - or Build it by youself using [definition file](https://github.com/mitoclub/nemu-pipeline/blob/master/singularity/pipeline.def)

3. 