**Databases used in taxonomic annotation script:**

>Custom-made GTDB database - r207

This GTDB database was made following this procedure:
1) Download protein predictions of all GTDB species-representatives in release r207
2) Cluster sequences within each genome at a 97% identity level (just to remove any redundancy) and then cluster sequences from all genomes at 99% identity level
3) Format the dataset into a NCBI-style database with nodes.dmp, names.dmp, merged.dmp and delnodes.dmp files as well as generate an accession2taxid file. For this, I used already available scripts that can be found at https://github.com/nick-youngblut
4) Format the database for diamond

## Taxonomic classification script

Using the a local GTDB protein database, a bash script was used to taxonomic classify HiFi reads.

Here is an overview of the steps performed in the script. There are several reformatting and other steps involved but these are the key ones:

1) Diamond blastp search against the GTDB or NCBI NR database, with some initial thresholds to prevent false positives and keep only a range of good hits. Parameters used: --id=50, --query-cover=60, --top=5, --fast
2) Use the Last Common Ancestor (LCA) algorithm from taxonkit to calculate the LCA for each protein
3) Combine all LCA's from each protein into a list for each contig and then calculate the LCA for each contig
4) Convert LCA taxid for each contig into lineage and produce a 3-column tab-delimited file in the following format:
Column 1 = contig name, Column 2 = taxid of LCA, Column 3=Lineage of LCA
