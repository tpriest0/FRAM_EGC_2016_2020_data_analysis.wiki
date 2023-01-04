## Read functional profiling

The metagenomic hifi reads were functionally annotated using a custom bash script. The bash script effectively runs a number of different annotation steps in sequence and then combines the outputs into a tabular table format. 

Outlined below are the steps that are taken within the bash script in terms of searching against databases. The input used is the fasta formatted raw read file containing PacBio HiFi reads.

### Step 1: Gene prediction

Open reading frames were predicted using prodigal (v2.6.3):

`prodigal -i file.fasta -m -g 11 -p metagenome -f sco -q -c`

### Step 2: Gene annotation against UniProtKB (Swiss-Prot) database

The review UniProtKB (Swiss-Prot) database was downloaded from - https://www.uniprot.org/help/downloads - in February 2022. The downloaded fasta file was converted into a diamond (v2) database using the following command:

`diamond makeblastdb -in uniprotkb_database.fasta -db uniprotkb_database.dmnd -threads 20`

A diamond blastp search was then performed using the predicted amino acid gene sequences against the UniProtKB database (release 02.2022):

`diamond blastp --query gene_seqs.faa --db uniprotkb_database.dmnd --evalue 1E-10 --id 40 --query-cover 50 --sensitive --threads 20`

### Step 3: Barrnap used to identify SSU rRNA sequences

Barrnap was used to predict rRNA gene sequences. In order to be applicable for all types of data, barrnap is run sequentially against the bacteria, archaea and eukarya kingdoms and the results subsquently concatenated and dereplicated (in the case that hits were identified for the same sequence whilst running under archaea and bacteria mode).

- Barrnap is run with default settings




> Pfam - entire Pfam hmm profile database obtained May 2022

> dbCAN - version 10

> CAZyDB - 2021

> MEROPS - version 12.1

> SulfAtlas - version 1.3

> TonB TIGRFAM profiles (TIGR01352, TIGR01776, TIGR01778, TIGR01779, TIGR01782, TIGR01783, TIGR01785, TIGR01786, TIGR02796, TIGR02797, TIGR02803, TIGR02804, TIGR02805, TIGR04056, TIGR04057)

> Transporter classification database (version from 20.08.2021)

> KEGG HMM database (version from April 2022)

### Step 1: Gene prediction
Open reading frames were predicted using fraggenescan 
- fraggenescan parameters: complete=1 train=sanger_5

### Step 2: Gene annotation against UniProtKB database
A diamond blastp search is performed using the predicted gene sequences against the UniProtKB database.
- diamond blast search parameters: '--evalue 1E-10 --id 40 --query-cover 50 --sensitive'

### Step 3: Barrnap to identify SSU rRNA sequences
Barrnap is used to predict rRNA gene sequences. In order to be applicable for all types of data, barrnap is run sequentially against the bacteria, archaea and eukarya kingdoms. 
- Barrnap is run with default settings

### Step 4: Hmmsearch against the entire pfam database 
A hmmsearch is performed using gene sequences against the entire pfam protein family database (pfam_A.hmm). 
- hmmsearch parameters: '--cut_ga'

The resulting hits are then further filtered to ensure a minimum query coverage of 40%. After applying this filtering step, the top domain hit per query is kept, based on lowest e-value and highest score. 

### Step 5: Kofamscan to obtain KEGG orthologous gene annotations
Kofamscan is a software that will perform searches against HMM profiles of the KEGG orthologous gene families. 
- Kofamscan parameters: '-E 0.0001 -f detail-tsv --report-unnanotated'

### Step 6: Hmmsearch against the Transporter Classification Database (TCDB)
The 1701 transporter families in the TCDB database are searched using hmmsearch. 
- hmmsearch parameters: '-E 1E-10'
The resulting hits are then further filtered to ensure a minimum query coverage of 40%. After applying this filtering step, the top domain hit per query is kept, based on lowest e-value and highest score.

### Step 7: CAZyme prediction using HMMscan against dbCAN database
The first CAZyme gene prediction is performed using HMMscan against the dbCAN database. The database file contains HMM profiles of CAZyme gene families, see the dbCAN website for more information about these.
-hmmscan parameters used: '-E 1E-15'

The output is then further filtered based on a minimum query coverage of 35%.

### Step 8: CAZyme prediction using blastp against CAZy database
At this stage, the predicted CAZyme gene sequences produced from the dbCAN search are then used in a diamond blastp search against the CAZydb. The reason for using the predictions by dbCAN is because we only want annotations when both databases identify the gene as belonging to a CAZy family. 
- diamond blast search parameters: '-E 1E-20 -k 1 --query-cover 50 --id 40 --sensitive' 

### Step 9: Prediction of TonB-dependent transporters using TIGRFAM HMM profiles
A set of TIGRFAM HMM profiles that encompass different TonB-dependent transporter gene families are searched using hmmscan. 
- hmmscan parameters: 'cut_ga'

The resulting hits are then further filtered to ensure an e-value <1E-5 and minimum query coverage of 40%. After applying this filtering step, the top domain hit per query is kept, based on lowest e-value and highest score.

### Step 10: Prediction of peptidases using the MEROPS database
MEROPS is a database specifically curated for peptidases. This step involves running a blastp search against the representative protein sequences from each peptidase family in the MEROPS database.
- diamond blast search parameters: '-E 1E-4 -k 1 --query-cover 50 --id 40 --sensitive'

### Step 11: Prediction of sulfatase genes using the SulfAtlas database 
SulfAtlas is a database specifically curated for sulfatase genes, although it contains other genes too. The search against this database is performed using diamond blastp.
- diamond blast parameters: '-k 1 --evalue 1e-5 --query-cover 50 --id 40 --sensitive' 


## Read taxonomic profiling 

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
