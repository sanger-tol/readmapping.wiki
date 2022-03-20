## Samplesheet input
You will need to create a samplesheet with information about the samples you would like to analyse before running the pipeline. Use this parameter to specify its location. It has to be a comma-separated file with 4 columns, and a header row as shown in the examples below.

```
--input '[path to samplesheet file]'
```

### Multiple runs of the same sample
The `sample` identifiers have to be the same when you have re-sequenced the same sample more than once e.g. to increase sequencing depth. The pipeline will analyse each library individually and then merge them by datatype before performing downstream analysis. Below is an example for the same sample sequenced across 3 lanes of HiC:

```
sample,datatype,datafile,library
sample1,hic,hic1.cram,lib1
sample1,hic,hic2.cram,lib2
sample1,hic,hic3.cram,lib3
```

### Full samplesheet
The samplesheet can have as many columns as you desire, however, there is a strict requirement for the first 4 columns to match those defined in the table below.

A final samplesheet file consisting of both HiC and PacBio data may look something like the one below. 

```
sample,datatype,datafile,library
sample1_T1,hic,hic1.cram,lib1
sample1_T2,hic,hic2.cram,lib2
sample1_T3,hic,hic3.cram,lib3
sample1_T4,pacbio,pacbio1.bam,pacbio1
sample1_T5,pacbio,pacbio2.bam,pacbio2
```

| Column     | Description |
|------------|-------------|
| `sample`   | Custom sample name. This entry will be identical for multiple sequencing libraries/runs from the same sample. Spaces in sample names are automatically converted to underscores (_). |
| `datatype` | Type of sequencing data. Must be one of `hic`, `Illumina`, `pacbio`, or `ont`. |
| `datafile` | Full path to read data file. Must be `bam` or `cram` for `hic` and `illumina`. Must be `bam` for `pacbio`. Must be `fastq.gz` or `fq.gz` for `ont`. |
| `library`  | (Optional) The library value is a unique identifier which is assigned to read group (`@RG`) ID. If the library name is not specified, the pipeline will auto-create library name using the data filename provided in the samplesheet. |

An [example samplesheet](https://github.com/sanger-tol/readmapping/blob/main/test/samplesheet.csv) has been provided with the pipeline.

## Alignment options
