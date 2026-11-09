BBD Metagenome: Binning
================
Jahnavi Pothuri
2026-11-09

# Genome Binning using MetaBAT2

## Objective

This step is performed to assemble contigs from th eblack band disease
(BBD) metagenome into genomic bins using MetaBAT2. These bins are a
group of DNA sequences that are predicted to originate from the same
microbial genome. The resulting bind provide the basis for assessing
genome completness, determining microbial taxonomy and investigating
fucntional genes within the BBD microbial community.

## Background

The flye assembly from the previous step produced contigs from nanopore
sequencing reads obtained from the BBD microbial community.

The original DNA sample contained multiple microbes, the assembled
contigs may originate from different microbial species or strains.

Genome binning is used to group that contigs that are likely to belong
to the same microbial genome.

MetaBAT2 is an automated metagenomic binning algorithm designed to
reconstruct candidate microbial genomees from assembled metagenomic
sequences (Kand et al., 2019).

## Methods

### 1. Preparing the working directory

Metabat directory created within ‘bbd-metagenome’ repository.

``` bash
cd ~/bbd-metagenome/metabat
```

This directory is used to store the input files and results generated
during the genome-binning analysis.

### 2. Extracting contig depth information

Extract the contig depth informationf rom the flye assembly information
file using the following command:

``` bash
cat ../flye/bbd/assembly_info.txt | grep -v '#' | awk '{OFS="\t";print $1,$3}' > depths_bbd.txt
```

The command reads the ‘assembly_info.txt’ file produced during flye
assembly. The ‘grep
-v’\#’`component removes lines with`\#`character, while`awk`extracts the first and third colums and formats thge output as tab-separated values. The extracted information was saved in a file names`depths_bbd.txt\`.

### 3. Reordering the assembled contigs

The assembled contigs were reordered according to the sequence
identifiers in depth information file using the following command:

``` bash
cat depths_bbd.txt | awk '{print $1}' | xargs samtools faidx ../flye/bbd/assembly.fasta > assembly_bbd_ordered.fasta
```

The `awk` command extracts the contig identifiers from the
`depths_bbd.txt`. These are then passed to `samtools faidx`, which
retrieves the corresponding sequences from the flye assembly FASTA file.
The reordered sequences were saved in `assembly_bbd_ordered.fasta`. This
ensures the FASTA sequences followed the order sepcified by the
extracted contih depth information.

### 4. Running MetaBAT2

Genome binning using MetaBAT2 with the following command:

``` bash
metabat2 -i assembly_bbd_ordered.fasta -a depths_bbd.txt --cvExt -o bins_bbd/metabat --seed 5
```

MetaBAT2 uses information about the assembled contigs to group sequences
that are predicted to originate from the same microbial genome. The
resulting genome bins were stored in the `bins_bbd` directory.

## Results

The MetaBAT2 workflow was applied to the assmebled bbd-metagenome using
the reordered contig sequences and extracted depth information. The
generated bins were utilised for subsequent genome-quality assessment
using CheckM.

## Interpretation

Genome binning is an important step in analysing metagenomic data
because DNA sequences from different microbes are combined within the
original sample. MetaBAT2 groups assembled contigs into genomic bins
based on sequence characteristics and depth information. Each bin may
represent a partial or relatively complete microbial genome. However,
the accuracy and completness of these bins cannot be established from
binning alone. Further quality assessment is therefore required to
determine the completeness and contamination of the resulting genome
bins.

## Conclusion

Extracting depth information, reordering the assembled sequences and
performing genome binning is performed using MetaBAT2. The purpose of
this analysis was to organise the assembled bbd-metagenome into genomic
bins that could be investigated individually. These bins provide the
input for the next stages, where CheckM is used to evaluate genome
completeness and contamination.

## Reference

Kang, D. D., Li, F., Kirton, E., Thomas, A., Egan, R., An, H., & Wang,
Z. (2019). MetaBAT 2: An adaptive binning algorithm for robust and
efficient genome reconstruction from metagenome assemblies. PeerJ, 7,
e7359. <https://doi.org/10.7717/peerj.7359>
