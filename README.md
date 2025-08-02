
<!-- README.md is generated from README.Rmd. Please edit that file -->

# methylbridgeR

<!-- badges: start -->

[![Codecov test
coverage](https://codecov.io/gh/CogDisResLab/methylbridgeR/graph/badge.svg)](https://app.codecov.io/gh/CogDisResLab/methylbridgeR)
<!-- badges: end -->

A package for integrating diverse DNA methylation data from different
platforms.

The goal of methylbridgeR is to provide a robust computational framework
for integrating and harmonizing DNA methylation data from different
technologies, such as Whole-Genome Bisulfite Sequencing (WGBS) and
microarray platforms (e.g., Illumina 450k/EPIC). This package aims to
solve the problem of mapping, normalizing, and bridging these datasets
to enable consistent cross-platform comparisons and downstream analyses
like deconvolution.

Project Status This package is currently in active development. Core
functionalities are being implemented to address the challenges of data
ingestion, genomic coordinate standardization, intelligent mapping, and
quantitative normalization between platforms.

Installation You can install the development version of methylbridgeR
from GitHub like so:

# install.packages(“devtools”)

devtools::install_github(“your-github-username/methylbridgeR”)

(Note: Please replace “your-github-username” with your actual GitHub
username once the repository is created.)

Example This is a basic example which shows you how to use a core
functionality of methylbridgeR: mapping probes from an array reference
to your higher-resolution WGBS data and generating a unified matrix for
deconvolution.

First, let’s load the package and some example data (conceptual):

# Load the package

library(methylbridgeR) library(dplyr)

# — Conceptual Example Data —

# In a real scenario, you would load your actual data

# from the ‘data-raw/’ directory.

# 

# A WGBS dataset with CpG methylation values

wgbs_data \<- tibble( chr = c(“chr1”, “chr1”, “chr1”), start = c(100,
105, 115), end = c(101, 106, 116), cell1 = c(0.9, 0.8, 0.1), cell2 =
c(0.85, 0.75, 0.15) )

# An array annotation for a single probe

array_annotation \<- tibble( probe_id = “cg12345”, chr = “chr1”, start =
110, end = 111 )

# — Use the mapping function —

# Map the array probe to the WGBS data using a window-averaging strategy.

# The ‘map_array_to_wgbs’ function would be a core feature of the package.

mapped_data \<- map_array_to_wgbs( wgbs_data = wgbs_data,
array_annotation = array_annotation, mapping_strategy =
“window_averaging”, window_size = 20 )

# Show the result - a unified, normalized matrix

print(mapped_data)

# You can then use this data to generate a signature matrix

# for deconvolution.

# signature_matrix \<- generate_signature_matrix(mapped_data, cell_states = …)

This will produce a table of methylation values from your WGBS data,
summarized to match the locations of your array probes, which is
essential for creating a signature matrix.

What is special about using README.Rmd instead of just README.md? You
can include R chunks like so:

summary(cars)

You’ll still need to render README.Rmd regularly, to keep README.md
up-to-date. devtools::build_readme() is handy for this.

You can also embed plots, for example:

plot(pressure)

In that case, don’t forget to commit and push the resulting figure
files, so they display on GitHub and CRAN.
