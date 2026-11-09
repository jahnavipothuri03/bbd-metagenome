BBD Metagenome: Gene Annotation
================
Jahnavi Pothuri
2026-11-09

<!--
Explain what this step does and why, and copy each command you ran into a
bash chunk. R chunks run from the top of the repository.
-->

# Gene Annotation of the BBD Metagenome using Prokka

## Objective

The objective is to identify genes within the selected genomic bins from
the black band disease (BBD) metagenome and assign functional
annotations using prokka. This analysis aims to characterize the
functional potential of the microbial community and generate gene
annotation data for subsequent metabolic pathway analysis.

## Background

Metagenomic binning produces groups of DNA sequences that may represent
individual microbial genomes. However, the sequences alone do not
identify which genes are present or perform functions.

Prokka is a bioinformatics tool used for rapid annotation of prokaryotic
genomes. It predicts gene sequences and uses information from homologous
genes to assign possible names and functions (Seemann, 2014).

Genes that cannot be assigned a specific function may be annotated as
hypothetical proteins.

Functional annotation is particularily important in BBD metagenome as
different microbial groups may contribute to disease-associated within
metabolic processes.

## Methods

### 1. Preparing the Prokka working directory

Change the directory to `prokka` within the `bbd-metagenome` repository
for gene annotation. The command is as follows:

``` bash
cd ~/bbd-metagenome/prokka
```

### 2. Identifying the selected genomic bins

The genomic bins selected during the checkm analysis were listed in
`checkm/bbd_topbins.txt`. The following commands displays their
identifiers:

``` bash
cat ../checkm/bbd_topbins.txt
```

### 3. Testing prokka on a single genomic bin

Prokka demosntrated using the genomic bin `metabat.5`.

``` bash
bin=metabat.5
prokka --cpus 2 --outdir $bin --prefix $bin ../metabat/bins_bbd/${bin}.fa
```

The `--cups 2` limits prokka to two CPUs. The `--outdir` option
specifies the directory in which annotation files are saved, while
`--prefic` determines the use for output files. The input FASTA file
contains the genomic seqences assigned to the selected bin.

Running prokka on one bin allows its annotation process and output
ffiles to be examined before processing all selected bins.

### 4. Inspecting the intial annotation files

Check the output directory using:

``` bash
ls metabat.5
```

Several output files containing predicted gene sequences and functional
annotations produced. The main files include:
`.tsv, .faa, .ffn, .gff, .txt` The `.tsv` files contain gene identifiers
and functional information, including gene names and enzyme comission
(EC) numbers.

### 5. Create the prokka SLURM script

Annotate all selected genomic bins, as specified, a SLURM script named
`run_prokka.sh` is created. The script contained the following command:

``` bash
#!/bin/bash
#SBATCH --time=90
#SBATCH --cpus-per-task=2 --mem=2gb

echo "Starting prokka in $(pwd) at $(date)"

shopt -s expand_aliases
alias prokka='apptainer run -B /pvol/:/pvol /pvol/data/sif/prokka.sif prokka'

while read bin;do
   prokka --cpus 2 --outdir $bin --prefix $bin "../metabat/bins_bbd/${bin}.fa";
done < ../checkm/bbd_topbins.txt

echo "Finished prokka in $(pwd) at $(date)"
```

The script requested 90 minutes runtime, two CPUs and 2GB of memory. The
`apptainer` command provides access to prokka software. The `while` loop
read each selected bin identifier from `bbd_topbins.txt` and ran prokka
on its corresponding FASTA file. Separate output directories were
specified for each genomic bin to be organised by bin identifier.

### 6. Submitting the prokka job

The SLURM job was submitted using:

``` bash
sbatch run_prokka.sh
```

This processes all selected genomic bins.

### 7. Checking the prokka job status

SLURM queue is checked using:

``` bash
squeue
```

The job output can also be inspected using:

``` bash
tail slurm-XXX.out
```

Here, `xxx` represents the actual SLURM job number. The value is
`slurm-541.out`. Successful completion should produce a final log
message indicating that the prokka job has finished.

### 8. Examining the gene annotation table

The prokka `.tsv` file is an important output functional file for
analysis.

The annotation table can be checked using:

``` bash
head metabat.5/metabat.5.tsv
```

This table includes information such as gene locus identifiers,
predicted gene names, EC numbers, COG identifiers and predicted protein
products.

## Results

The prokka workflow is used to generate gene annotation files for
selected genomic bins from the BBD metagenome. A total of 18 `.tsv`
annotation files were identified withhin the prokka output directories.

### Gene annotation of metabat.5

The annotation table for `metabat.5` contained 658 annotated features,
excluding the header row were predicted coding sequences (CDS) labelled
as hypothetical proteins. These sequences have unique locus identifiers
but lacked specific gene names and functional annotations.

The annotation table contained columns for locus tags, feature types,
sequence lengths, predicted gene names, enzyme comission (EC) numbers,
COG identifiers and predicted protein products.

## Interpretation

Prokka gene annotation provides information about the potential
biological functions encoded within the genomes of microbes associated
with BBD.

The homologus genes allows functions to be assigned to predicted coding
sequences. However, computational predictions do not directly
demonstrate gene expression or metabolic activity.

Genes annotated as hypothetical proteins indicate a specific function
could not be assigned using the available annotation information.

Incomplete genomic bins may lack genes with complete microbial genomes.
Therefore, the absence of a particular annotated gene does not
demonstrate the absence of its biological function.

The functional information generated by prokka provides the input
required for the subsequent MinPath analysis, where EC numbers are used
to estimate potential metabolic pathways.

## Conclusion

Prokka provides a method for predicting and annotating genes within
selected genomic bins from the BBD metagenome.

The resulting annotations help characterize the functional potential of
the microbial community and provide information for further
investigation of metabolic processes.

The gene annotation tables, precisely their EC numbers form the basis
for the subsequent MinPathh metabolic pathway analysis.

## Reference

Seemann, T. (2014). Prokka: Rapid prokaryotic genome annotation.
Bioinformatics, 30(14), 2068–2069.
<https://doi.org/10.1093/bioinformatics/btu153> .
