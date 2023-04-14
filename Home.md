## What is NeMu-pipeline?


intro 
about nextflow & dolphinnext


link to paper

## Getting started

To run pipeline in interactive mode user should use our [web page](https://biopipelines.kantiana.ru/dolphinnext/)

1. In the login form you can use default login data (login: test, password: dolphin).<br>
Also you can write us (MAIL TODO) and get get your own accout.???

![Login](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/login.png)

2. 

![Login](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/first_page.png)

![Login](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/nemu_interface.png)

![Login](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/common_run.png)

<!-- ![Login](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/.png) -->


## Advanced usage

To run pipeline simultaneously on many genes, user may use linux console.

### Dependencies

1. Linux (Ubuntu. Mint, etc.)
2. Nextflow 22.10.7.5853+
3. Singularity
4. Downloaded or builded singularity image with all dependensies

### Preparation to run

1. Access pipeline file and config:

```bash
git clone https://github.com/mitoclub/nemu-pipeline.git

```

2. Build or download singularity container

    - Download pipeline image using [link]() (~2Gb)
    - or Build it by youself