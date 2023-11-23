# Advanced usage

To run pipeline on custom big sequences files or many genes, user may run NeMu-pipeline on own server.

## Dependencies

1. Linux (e.g. Ubuntu)
2. Nextflow 22.10.1.5828
3. Singularity 3.10.2

## Run NeMu-pipeline on own sequences

1. Access pipeline file and config:

    - Latest version of the pipeline stored [here](https://github.com/mitoclub/nemu-pipeline/tree/master/pipeline)

2. Download or build singularity container

    - Download singularity container using [link](https://biopipelines.kantiana.ru/nemu_resources/image_pipeline_latest.sif)
    - or build it by youself using [definition file](https://github.com/mitoclub/nemu-pipeline/tree/master/singularity)

3. Modify config file according to your computer resources
    - set executor ('local' for local execution, 'slurm' for execution with Workload Manager Slurm) **process.executor**
    - set path to singularity container **process.container**
    - set options for container run (**--bind** option for path binding inside container) **singularity.runOptions**
    - set number ot used cpu threads **executor.$local.cpus** (for nextflow) and **params.njobs** (for pipeline)
    - set all **Basic Parameters**
    - optionally set **Advanced Parameters**
4. Execute in console

    ```bash
    PATH_TO_CONFIG=...
    PATH_TO_PIPELINE=...
    PATH_TO_SEQUENCES=...
    SPECIES_NAME=...
    OUTDIR=...

    nextflow -c $PATH_TO_CONFIG run $PATH_TO_PIPELINE --outdir $OUTDIR
    # OR if you want to use single config for many input sequence files, you may pass parameters as bash arguments (--parameter value)
    nextflow -c $PATH_TO_CONFIG run $PATH_TO_PIPELINE --sequence $PATH_TO_SEQUENCES --species_name $SPECIES_NAME --outdir $OUTDIR
    ```

5. Pipeline will create directory $OUTDIR and write out all output files in subdirectories

Additionally, the user has the option to utilize GNU parallel or Slurm for the simultaneous execution of multiple files. This allows for efficient processing and faster completion of tasks.
