## Raw data

A total of 84 samples of 16S amplicon sequences were generated. The samples were collected using autonomous samplers attached to fixed moorings over a four-year period in the East Greenland Current of the Fram Strait. More specifically, two locations were sampled for a period of two years each (one from 2016 - 2018 and one from 2018 - 2020). The samples include 1 L of seawater filtered onto a 0.2 µm membrane filter. For more details on sampling, see 'Materials and Methods' section of our paper.

### Processing of raw data 

### Processing of 16S amplicon data using DADA2

The 16S amplicon data was processed using the DADA2 program in RStudio. A copy of the R script used is provided under the 'Scripts' section of this repository.

The output from the DADA2 script along with the collected metadata was subsequently used for all statistical analysis and generation of figures. These files are also provided under the 'Data' section of this repository and include: 

1. FRAM_RAS_EGC_ASV_raw (ASV abundance matrix - output from DADA2 pipeline)
2. FRAM_RAS_EGC_ASV_rel (ASV relative abundance matrix - output from DADA2 pipeline)
3. FRAM_RAS_EGC_ASV_taxa (ASV taxonomic classification matrix - output from DADA2 pipeline)
4. FRAM_RAS_EGC_ASV_meta (Metadata and measured environmental parameters for amplicon sampling time points)

### Statistical analysis of 16S amplicon data

Using the input files above, we performed an array of statistical analyses in order to investigate the ecology of microbial communities over the sampled four-year time period. A complete R-Script for this analysis is provided under the 'Scripts' section of this repository.