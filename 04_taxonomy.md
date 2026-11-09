BBD Metagenome: Taxonomy
================
Jahnavi Pothuri
2026-11-09

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

# Taxonomic Classification of BBD MEtagenomic Bins using GTDB- Tk

## Objective

The objective is to assign taxonomic classifications to the genomic bins
selected during the checkm quality assessment using the genome taxonomy
database toolkit (GTDB-Tk). This analysis aimed to identify microbial
groups represented in the black band disease (BBD) metagenome and
provide taxonomic information for subsequent functional analyses.

## Background

Metagenomic assembly and binning allow DNA sequences from a microbial
community to be grouped into microbial genomes. Genomic bins however, do
not provide information about the taxonomic identities of the organisms.
GTDB-Tk is a bioinformatics tool used to classify bacterial and archaeal
genomes using the Genome Taxonomy database (Chaumeil et al., 2020).

## Methods

### 1. Prepare the GTDB-Tk working directory

Change the directory to `gtdbtk` directory within in the bbd-metagenome
repository.

``` bash
cd ~/bbd-metagenome/gtdbtk
```

This directory contains `genomes` subdirectory, which was used to store
copies of the genomic bins selected for taxonomic classfication.

### 2. Identify the selected genomic bins

The selcted bin identifiers were saved in `checkm/bbd_topbins.txt`. The
following command is used to display the bin identifiers:

``` bash
while read bin;do echo $bin;done < ../checkm/bbd_topbins.txt
```

The `while` loop reads each bin identifier from the text file and prints
it to the terminal. Therefore, the selected bins are checked before
copying their corresponding FASTA files.

### 3. Constructing the genomic bin file paths

To display the file path corresponding to each selected bin this command
is used:

``` bash
while read bin;do echo "../metabat/bins_bbd/${bin}.fa";done < ../checkm/bbd_topbins.txt
```

The command added `../metabat/bins_bbd/` and the `.fa` file extension to
each bin identifier.

### 4. Copying the selected bins

The selected genomic bin FASTA files were moved into `genomes` directory
using:

``` bash
while read bin;do cp "../metabat/bins_bbd/${bin}.fa" genomes;done < ../checkm/bbd_topbins.txt
```

This command copies the FASTAA file to each selected bin into the
directory used as input for GTDB-Tk. The contents of the directory were
checked using:

``` bash
ls genomes
```

### 5. Creating the GTDB-Tk SLURM script

A shell script named `run_gtdbtk.sh` was prepared within the `gtdbtk`
directory following the SLURM script:

``` bash
#!/bin/bash
#SBATCH --time=120
#SBATCH --cpus-per-task=2 --mem=56gb

echo "Starting gtdbtk in $(pwd) at $(date)"

shopt -s expand_aliases
alias gtdbtk='apptainer run -B /pvol:/pvol,/pvol/data/mg/gtdbtkdata/release207_v2/:/refdata /pvol/data/sif/gtdbtk.sif'

gtdbtk classify_wf -x fa --cpus 2 --genome_dir genomes --out_dir out --skip_ani_screen

echo "Finished gtdbtk in $(pwd) at $(date)"
```

The script needed a maximum runtime of 120 minutes, two CPUs and 56 GB
of memory. The `apptainer` command gives access to the GTDB-Tk software
and its reference database. The `classify_wf`command performed taxonomic
classification of the genomic bins. The `-x fa` option specified the
FASTA file extension, `--genome_dir genomes` identified the input
directory and `--out_dir out` specified the output directory. The
`--skip_ani_screen` option instructed GTDB-Tk to skip initial average
nucleotide idntity screening stage.

### 6. Submit the GTDB-Tk job

The SLURM script was submitted using:

``` bash
sbatch run_gtdbtk.sh
```

GTDB-Tk was used to classify the selected genomic bins against the
reference taxonomy.

### 7. Checking the classification results

Check bacterial classification summary using:

``` bash
ls -l out/gtdbtk.bac120.summary.tsv
```

The file `gtdbtk.bac120.summary.tsv` contains the taxonomic
classfications produced for bacterial genomic bins.

### 8. Copying the summary file for GitHub

Copy the classification summary from the `out` directory into the main
`gtdbtk` directory.

``` bash
cp out/gtdbtk.bac120.summary.tsv .
```

Save a copy directly within `gtdbtk` makes the summary file available
for version control and includes in the GitHub repository.

### 9. Alternative

Use prepared assembly and genomic bins as an alternative classfication
summary as independt assembled bins may have different identifiers.

``` bash
cp /pvol/data/mg/bbd/gtdbtk/out/gtdbtk.bac120.summary.tsv .
```

## Results

The GTDB-Tk classification summary was available as:
`gtdbtk/gtdbtk.bac120.summary.tsv` resulting to provide information
about the taxonomic identities of the 15 selected genomic bins.

## Interpretation

Taxonomic classification provides information about the microbial groups
represented in the genomic bins recovered from the BBD metagenome.

The `contig_328` to Bacteroidota indicates that this bin contains
genomic sequences associated with a bacterial lineage within that
phylum.

Incomplete genomic bins, limited phylogenetic information and
differences in reference database affects taxonomic classification.
Therefore, unresolved classifications should not automatically be
interpreted as a bin represents a previously unknown microbial species.

## Conclusion

GTDB-Tk was used to obtain taxonomic information for genomic bins
selected from the BBD metagenome. The classification summary identifed
bacterial lineages represented among the selected bins, including for
`contig_328`.

Thus, these results contribute to understanding the microbial
composition of the BBD community and provide taxonomic context for
subsequent functional annotation and metabolic pathway analysis.

## Reference

Chaumeil, P.-A., Mussig, A. J., Hugenholtz, P., & Parks, D. H. (2020).
GTDB-Tk: A toolkit to classify genomes with the Genome Taxonomy
Database. Bioinformatics, 36(6), 1925–1927.
<https://doi.org/10.1093/bioinformatics/btz848>
