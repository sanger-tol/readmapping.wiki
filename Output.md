This document describes the output produced by the pipeline. Most of the information is taken from a full-sized test dataset run for the pipeline using a command similar to the one below:

```
nextflow run nf-core/rnaseq -profile test_full,<docker/singularity/institute>
```

The directories listed below will be created in the results directory after the pipeline has finished. All paths are relative to the top-level results directory.

## Pipeline overview
The pipeline is built using [Nextflow](https://www.nextflow.io/) and processes data using the following steps:

### Prepare genome
- [gunzip]() – Uncompress genome FASTA file
- [bwamem2]() – Untar provided bwa-mem2 index folder or create an index
- [minimap2]() – Untar provided minimap2 index folder or create an index

### Read mapping
- HiC - 
- PacBio – 
- Illumina – 
- Nanopore – 

### Convert & Statistics
- Convert to CRAM
