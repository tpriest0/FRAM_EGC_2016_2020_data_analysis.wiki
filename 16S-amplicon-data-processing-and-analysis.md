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

1. [FRAM_RAS_EGC_ASV_raw](https://github.com/tpriest0/FRAM_EGC_2016_2020_data_analysis/blob/main/FRAM_RAS_EGC_ASV_raw.txt) (ASV abundance matrix - output from DADA2 pipeline)
2. FRAM_RAS_EGC_ASV_rel (ASV relative abundance matrix - output from DADA2 pipeline)
3. [FRAM_RAS_EGC_ASV_taxa](https://github.com/tpriest0/FRAM_EGC_2016_2020_data_analysis/blob/main/FRAM_RAS_EGC_ASV_taxa.txt) (ASV taxonomic classification matrix - output from DADA2 pipeline)
4. [FRAM_RAS_EGC_ASV_meta](https://github.com/tpriest0/FRAM_EGC_2016_2020_data_analysis/blob/main/FRAM_RAS_EGC_ASV_meta.txt) (Metadata and measured environmental parameters for amplicon sampling time points)

The complete statistical analysis pipeline along with the code for generating figures is provided as a single R script under the 'Scripts' section of this repository:

[R_script_statistical_analysis_and_figures.R](https://github.com/tpriest0/FRAM_EGC_2016_2020_data_analysis/blob/main/R_script_for_statistical_analysis_and_figures.R)

Using the 4 data files above along with the statistical analysis R script, you should be able to replicate our results and most of the figures from our paper.
  