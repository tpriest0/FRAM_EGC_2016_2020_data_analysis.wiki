## Raw data

A total of 84 samples were subject to DNA extraction, 16S rRNA gene amplification and paired-end short-read sequencing (Illumina). The samples were collected using autonomous samplers attached to fixed moorings over a four-year period in the East Greenland Current of the Fram Strait. More specifically, two locations were sampled for a period of two years each (one from 2016 - 2018 and one from 2018 - 2020). The samples include 1 L of seawater filtered onto a 0.2 µm membrane filter. For more details on sampling, see 'Materials and Methods' section of our paper.

### Processing of raw 16S rRNA gene amplicon data

The 84 samples were sequenced in __XXXX___ number of libraries.

Step 1) Demultiplex libraries

Libraries were demultiplex using ______, with the following command:


Step 2) Quality filtering

The sequences were subject to quality filtering using ______, with the following command:



### Generating Amplicon Sequence Variants using DADA2

The 16S amplicon data was processed using the DADA2 program in RStudio. A copy of the R script used is provided under the 'Scripts' section of this repository.

The output from the DADA2 script along with the metadata for the samples was subsequently used for all statistical analysis in our study.

These files are provided under the 'Data' section of this repository and include: 

1. FRAM_RAS_EGC_ASV_raw (ASV abundance matrix - output from DADA2 pipeline)
2. FRAM_RAS_EGC_ASV_rel (ASV relative abundance matrix - output from DADA2 pipeline)
3. FRAM_RAS_EGC_ASV_taxa (ASV taxonomic classification matrix - output from DADA2 pipeline)
4. FRAM_RAS_EGC_ASV_meta (Metadata and measured environmental parameters for amplicon sampling time points)

The complete statistical analysis pipeline along with code for generating figures is provided under the 'Scripts' section of this repository and is called:



Using the 4 input files above along with the statistical analyses R-script, you should be able to replicate our results and most of the figures from our paper.

The following section provides more detail on the statistical analysis performed.  

### Statistical analysis of 16S amplicon data

Using the input files above, we performed an array of statistical analyses in order to investigate the ecology of microbial communities over the sampled four-year time period. A complete R-Script for this analysis is provided under the 'Scripts' section of this repository.