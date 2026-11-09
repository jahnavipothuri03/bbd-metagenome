BBD Metagenome: Assembly
================
Jahnavi Pothuri
2026-11-05

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

# Metagenome Assembly using Flye

## Objective

The objective of this step is to assemble the Oxford Nanopore
Sequenecing reads from a black band disease (BBD) microbial community
into longer contiguous DNA sequences (contigs) using flye. The assembled
sequences would be used for genome binning and subsequent fucntional
analysis.

## Background

The sequencing data is collected from BBD samples from infected
*Acropora hyacinthus* colonies at Orpheus ISland in 2023. The DNA was
sequenced using an Oxford Nanopore MinION sequencer. A subset of the
sequencing data was provided for this workshop to reduce computational
analysis. Flye was selected to assemble the nanopore sequencing reads.
The metagenomic assembly mode was used as the sample contained microbial
community DNA rather than a single organism.

## Methods

### 1. Preparing the working directory

Navigate the ‘flye’ directory within ‘bbd-metagenome’ repository and
created a symbolic link to the provided nanopore sequencing dataset.

``` bash
cd ~/bbd-metagenome/flye
ln -s /pvol/data/metagenome_assembly/bbd_0.1.fastq.gz .
```

The input file, ‘bbd_0.1.fastq.gz’ contained the compressed sequencing
reads used for assembly.

### 2. Creating the Flye SLURM script

A shell script named ‘run_flye_bbd.sh’ inside the fflye directory is
created to use the SLURM job in the flye assembly. The script contained
the following commands:

``` bash
#!/bin/bash
#SBATCH --time=720
#SBATCH --cpus-per-task=12 --mem=20gb

echo "Starting flye bbd in $(pwd) at $(date)"

flye --nano-hq bbd_0.1.fastq.gz --threads 12 --out-dir bbd --meta

echo "Finished flye bbd in $(pwd) at $(date)"
```

The ‘–nano-hq’ specifies high-quality nanopore reads, while ‘–threads
12’ allocates the 12 processing threads. The ‘–out-dir bbd’ specifes the
output directory, and ‘–meta’ enables the metagenomic assembly mode. The
SLURM script has a maximum runtime of 720 minutes, 12 CPUs and 20 GB of
memory.

### 3. Submmitting and monitoring the asembly

Submit the flye assembly job using:

``` bash
sbatch run_flye_bbd.sh
```

The job queue is then monitoried using:

``` bash
squeue
```

The SLURM scirpt is used to determine whethe rthe assembly job is
completed successfully.

### 4. Checking the assembly output

After the assembly job is finished, the presence of the assembled FASTA
file was checking using:

``` bash
ls -l bbd/assembly.fasta
```

The output file ‘assembly.fasta’ contains the assembled contig sequences
and provides the input for the next stage of the analysis.

## Results

The Flye assembly was performed using the provided subset of nanopore
sequencing reads from the BBD micorbial community. The assembly output
was prepared for the subsequent genome-binning analysis using MetaBAT2.

## Interpretation

Metagenome assembly is an important initial step in reconstructing
genomic information from a complex microbial community. Flye assembles
nanopore sequencing reads into longer contigs, which can then be used to
investigate the genomic composition of the BBD microbial community. The
resulting assembled sequences provide the foundation for genome binning,
where contigs are grouped into bins that may represent individual
microbial genomes.

## Output Files

The main files associated with this step are: - ‘flye/run_flye_bbd.sh’ -
Shell script used to submit the flye assembly job -
‘flye/bbd/assembly.fasta’ - FASTA file containing the assembled
contigs. - ‘flye/bbd/assembly_info.txt’ - Assembly information used
during the subsequent binning step \## Conclusion This step established
the metagenome assembly workflow for the BBD nanopore sequenecing
dataset using flye. The assembled contigs form the basis for step 3 of
the workshop, where MetaBAT2 is used to group sequences into genomic
bins.
