## What is NeMu-pipeline?


intro 
about nextflow & dolphinnext


link to paper

## Getting started

### Run pipeline

To run pipeline in interactive mode user should use our [web page](https://biopipelines.kantiana.ru/dolphinnext/)

1. In the login form you can use default login data (login: test, password: dolphin).<br>
Also you can write us (MAIL TODO) and get get your own accout.???

![Login](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/1.login.png)

2. Next, select pipeline. **Nemu-pipeline** searches homologous sequences to input protein sequence in the custom databases using tblastn and then reconstruct mutational spectrum based on extracted nucleotide sequences. **Nemu-core** reconstruct mutational spectrum based on input nucleotide multiFASTA file. In point of fact **Nemu-pipeline** inherits all **Nemu-core** processes.

![first_page](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/2.first_page.png)

3. You can run pipeline clicking on green button **Run**

![nemu_interface](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/3.nemu_interface.png)

4. After that, choose or create project and enter run name and save it.

![enter_run_name](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/4.enter_run_name.png)

5. In the run settings page need to (1) select run envinment *minerva*, (2) fill required input arguments, (3) fill optional input argument and (4) press **Run** button. Don't change default run environment paramenters (image Path and RunOptions).

![run_settings](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/5.run_settings.png)

6. When you select sequence file, you must click **Add File** button, click **Upload Files**, click **Add Files**, after selecting files on your local machine click **Start Upload** and wait until **Select Files** button appears. Then  select *Collection Type* as "Single/List", **Add All Files** and enter **Collection Name** of your file and after finally click **Save  Files**. See our 5 minut video guide if you have some difficulties.

### Explore output

1. Processes execution timeline shows how many resourses processes utilised

![run_settings](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/6.timeline.png)

2. Output files located in different sections (Published directories (1)): log files in the **Logs** directory, tables in the **Tables** directory etc. Every file could be downloaded using special button (2). Output directories contain many files including intermediate ones.

![run_settings](https://github.com/mitoclub/nemu-pipeline/raw/master/figures/wiki/7.output.png)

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

    - Download pipeline image using [link]() TODO (~2Gb)
    - or Build it by youself using definition file