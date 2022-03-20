## Input / output options
Define where the pipeline should find input data and save output data.

#### `-input`
Path to comma-separated file containing information about the samples in the experiment.
> You will need to create a design file with information about the samples in your experiment before running the pipeline. Use this parameter to specify its location. It has to be a comma-separated file with 4 columns, and a header row. See [usage docs](https://github.com/sanger-tol/readmapping/wiki/Usage#samplesheet-input).
> 
> pattern: `^\S+\.csv$`

