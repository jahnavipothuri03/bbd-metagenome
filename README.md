# The Metagenome of Black Band Disease

## Author: Jahnavi Pothuri
## Program: Master of Marine Biology
## Institution: James Cook University
## Subject: MB5370 - Techniques in Marine Science 1
## Module: Marine Genomics - Workshop 4

# PROJECT OVERVIEW

This repository documents the metagenomic analysis of Black Band Disease (BBD) affecting the reef-building coral *Acropora hyacinthus*. the project applies bioinformatics techniques to Nanopore sequencing data to investigate microbial genomic composition and functional potential within a coral disease-associated microbial community.

The analytical workflow integrates genome assembly, genome binning, quality assessment, taxonomic classification, gene annotation and metabolic pathway reconstruction. Each analytical stages are documented using R Markdown, supporting transparency, reproducibility and scientific interpretation.


Assembly, binning and functional analysis of a nanopore metagenome from black band disease (BBD) on the coral *Acropora hyacinthus*, done for [Workshop 4](https://mb5370.bioinformatics.guide/workshop4.html) of the MB5370 Marine Genomics module.

# ANALYSIS 

Each link opens the knitted version of one RMarkdown file. Knit each .Rmd,
then add both the .md file and its _files folder (if there is one) to git.

1. [Assembly](01_assembly.md)
2. [Binning](02_binning.md)
3. [Bin quality](03_bin_quality.md)
4. [Taxonomy](04_taxonomy.md)
5. [Gene annotation](05_gene_annotation.md)
6. [Metabolic pathways](06_metabolic_pathways.md)

# REPOSITORY LAYOUT

Each step has a numbered RMarkdown file at the top of the repository and a folder where its commands are run.

| Step | Notes | Folder | Tool |
| --- | --- | --- | --- |
| Assembly | `01_assembly.Rmd` | `flye/` | Flye |
| Binning | `02_binning.Rmd` | `metabat/` | MetaBAT 2 |
| Bin quality | `03_bin_quality.Rmd` | `checkm/` | CheckM |
| Taxonomy | `04_taxonomy.Rmd` | `gtdbtk/` | GTDB-Tk |
| Gene annotation | `05_gene_annotation.Rmd` | `prokka/` | Prokka |
| Metabolic pathways | `06_metabolic_pathways.Rmd` | `minpath/` | MinPath |

`index.Rmd` joins all six steps into one web page. Knit it to make `index.html`.

<!--
Notes on working in this repository (you can delete this once you've read it):

- Every folder the analysis needs is already here, so you won't need mkdir.
  If a command complains that a folder doesn't exist, run pwd to check where
  you are.
- Run commands in the Terminal, then copy them into a bash chunk in the
  matching .Rmd. Knitting shows bash chunks but doesn't run them again, so
  long jobs and sbatch submissions won't be repeated.
- R chunks run from the top of the repository, so give paths like
  checkm/checkm_results_bbd.txt.
- Git ignores everything inside the analysis folders except shell scripts
  and small summary tables (.txt and .tsv files) saved directly in the
  folder. Reads, assemblies and bins are far too big for git. Never use
  git add -f to get around this.
-->

# TECHNICAL SKILLS DEVELOPED

## 1. Long-read metagenomic assembly using Flye
## 2. Metagenome-assembled genome (MAG) recovery using MetaBAT2
## 3. Genome completeness and contamination assessment using CheckM
## 4. Microbial taxonomic classification using GTDM-Tk
## 5. Gene prediction and functional annotation using Prokka
## 6. Metabolic pathway reconstruction using MinPath
## High-performance computing (HPC), Linux command-line tools and SLURM job submission.
## Reproducible scientific documentation using R Markdown and GitHub.

# RESEARCH RELEVANCE

This project strengthened my understanding of how genomic and bioinformatics approaches can complement traditional marine eecological research. Investigating microbial community composition and functional potential provides opportunities to explore coral disease processes, microbial interactions and reef ecosystem health.

The repository forms part of my postgraduate Marine Science ePortfolio and demonstrates the integration of computational biology, marine ecology and reproducible research parctices.

# ACKNOWLEDGEMENTS

This project was completed as part of the Marine Genomics module. The original workshop framework, teaching resources and repository template were provided through the subject. 
