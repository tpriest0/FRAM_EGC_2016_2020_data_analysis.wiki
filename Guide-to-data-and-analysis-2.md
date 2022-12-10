This wiki page describes the analysis and results presented in the manuscript "Variations in Atlantic water influx and sea-ice cover drive taxonomic and functional shifts in Arctic marine bacterial communities".

## Description of the raw data and files provided in this repository

For our study, a total of 84 samples of 16S amplicon sequences were generated along with nine PacBio HiFi read metagenomes.

The amplicon data spanned a total of four years (2016 - 2020), but incorporates two, two-year time-series from samples collected at two distinct locations using autonomous samplers attached to moorings in the East Greenland Current of the Fram Strait. 

The amplicon sequences were processed using DADA2 along with the SILVA NR99 Ref 138 database for taxonomic classification. For details on the DADA2 pipeline employed, see _________________________.

The data files and R script provided under this repository begin with the output from DADA2 (ASV abundances and taxonomy) and functional annotation of metagenomic reads and subsequently covers all analyses and generates the main figures presented in the manuscript.

## Files provided under this repository for replication of 16S amplicon analysis and results

In order to recreate the analysis performed during our study, we have provided the main input files along with an R script, available under the main branch of this repository. 

For the amplicon part of the analysis, the files provided include:
1. FRAM_RAS_EGC_ASV_raw (ASV abundance matrix - output from DADA2 pipeline)
2. FRAM_RAS_EGC_ASV_rel (ASV relative abundance matrix - output from DADA2 pipeline)
3. FRAM_RAS_EGC_ASV_taxa (ASV taxonomic classification matrix - output from DADA2 pipeline)
4. FRAM_RAS_EGC_ASV_meta (Metadata and measured environmental parameters for amplicon sampling time points)

For the metagenome part of the analysis, the files provided include:
1. FRAM_RAS_EGC_ASV_to_MAG (Results of 100% identity matches between ASVs and MAGs)
2. FRAM_RAS_EGC_community_functional_profile_long (Matrix containing functional gene annotations for all metagenomes)
3. FRAM_RAS_EGC_community_functional_profile_ALDEX_sig_enr_genes_detailed (Results from Aldex2 generated in the study, after manual curation)
4. FRAM_RAS_EGC_community_functional_profile_ALDEX_sig_enr_genes_grouped (Results from Aldex2 generated in the study, after manual curation)

## Analysis of metagenomic HiFi reads

The metagenomes are derived from nine samples collected during 2016-2017 and were generated on a PacBio Sequel IIe platform, resulting in HiFi reads. 

HiFi reads were taxonomically and functionally annotated using custom pipelines, see wiki pages on the right for details. 


