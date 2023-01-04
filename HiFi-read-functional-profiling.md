## Read functional profiling

The metagenomic HiFi reads were functionally annotated using a custom bash script. The bash script effectively runs a number of different annotation steps in sequence and then combines the outputs into a tabular table format. 

Outlined below are the steps that are taken within the bash script in terms of searching against databases. The input used is the fasta formatted raw read file containing PacBio HiFi reads.

All annotation steps were performed using either diamond blast (v2.0.11) or HMMER (v3.2.1) unless otherwise stated.

### Step 1: Prediction of open read frames and initial gene annotation

Open reading frames were predicted and an initial gene annotation obtained using Prokka (v1.14.6):

`prokka --quiet --centre X --compliant --outdir FILENAME --prefix FILENAME --genus FILENAME --cdsrnaolap --metagenome --cpus 1 FILENAME.fasta`

### Step 2: Annotation of carbohydrate-active enzymes

Carbohydrate-active enzymes (CAZymes) were annoted using a two-step process, including a hmmscan against the dbCAN database and diamond blastp search against the cazyDB database.

The dBCAN v10 and the CAZyDB (09242021 release) databases were downloaded from https://bcb.unl.edu/dbCAN2/download/

The dbCAN database was converted into a hmm profile database and queried against using HMMER with the following command:

`hmmscan --domtblout OUTPUT.dbCAN.out.dm --cpu 1 -E 1e-5 dbCAN-HMMdb-V10.txt INPUT.faa > OUTPUT.dbCAN.out`

The output domain hits were subsequently filtered by applying a "Minimum query coverage of 40%" threshold.

The genes that had a successful hit to the dbCAN database were then extracted and used for a search against the CAZyDB database. 

The CAZyDB database was converted into a diamond blast (v2) database and queried against using diamond blastp with the following command:

`diamond blastp -q OUTPUT_hits_from_dbcan_search.faa -d cazydb_2021_database.dmnd -p 20 -b 5 -o INPUT_CAZyme_seqs_diamond.out --outfmt 6 -k 15 --evalue 1e-20 --query-cover 40 --id 30 --more-sensitive --quiet`

### Step 3: Annotation of TonB-dependent transports (TBDT's)

A single, local HMM profile database was made using all available TIGRFAM HMM profiles for TBDTs, which includes TIGR01352, TIGR01776, TIGR01778, TIGR01779, TIGR01782, TIGR01783, TIGR01785, TIGR01786, TIGR02796, TIGR02797, TIGR02803, TIGR02804, TIGR02805, TIGR04056, TIGR04057.

This database was then searched using the following command:

`hmmscan --domtblout OUTPUT.TonB.out.dm --cpu 1 --cut_ga TonB_TIGRFAMS.txt INPUT.faa > OUTPUT.TonB.out`

The output domain hits were subsequently filtered by a minimum query coverage of 40% and a minimum e-value threshold of 1E-5.

### Step 4: Annotation of sulfatases

The SulfAtlas datbase (v1.3) was downloaded from - http://application.sb-roscoff.fr/blast/blast_sulfatlas/download.html - and converted into diamond v2 blast database.

Gene sequences were queried against the database using the following command:

`diamond blastp -q INPUT.faa -d sulfatlas_v1.3.dmnd -p 20 -b 5 -o OUTPUT.SulfAtlas_hits.out --outfmt 6 -k 1 --evalue 1e-5 --query-cover 50 --id 40 --sensitive --quiet`

### Step 5: Annotation of peptidases

The MEROPS datbase (v12.1) was downloaded from - https://www.ebi.ac.uk/merops/download_list.shtml (merops_scan version) - and converted into diamond v2 blast database.

Gene sequences were queried against the database using the following command:

`diamond blastp -q INPUT.faa -d merops_scan_12_1.dmnd -p 20 -b 5 -o OUTPUT.MEROPS_hits.out --outfmt 6 -k 1 --evalue 1e-5 --query-cover 50 --id 40 --sensitive --quiet`

### Step 6: Annotation of transporter genes

Transporter genes were annotated based on their assignment to transporter gene families designated in the Transporter Classification Database (TCD). The hmm profile version of the TCD was downloaded from https://www.tcdb.org/download.php 

Gene sequences were queried against the database using the following command:

`hmmscan --domtblout OUTPUT.transporters.out.dm --cpu 1 -E 1E-10 /bioinf/home/tpriest/databases/transporters/tcDoms/tcDomsGlobal/tcDoms.hmm {INPUT.faa > OUTPUT.transporters.out`

### Step 7: Annotation of genes using kofamscan and the KEGG database

The tool kofamscan (v1.3.0) was used to annotate genes against the HMM profile KEGG database. The HMM profile KEGG database was downloaded from - https://www.genome.jp/ftp/db/kofam/ - in November 2021.

Kofamscan was run using the following command:

`exec_annotation -o OUTPUT_kofam_annotations.txt --profile /databases/kofam/profiles/ -k /databases/kofam/ko_list -E 0.01 --cpu=20 -f detail-tsv --report-unannotated INPUT.faa`

## Read taxonomic profiling 

**Databases used in taxonomic annotation script:**

> Custom-made GTDB database - r207

This GTDB database was made following this procedure:

1) Download predicted gene, amino acid sequences in of all GTDB species-representatives (release r202) from - https://data.ace.uq.edu.au/public/gtdb/data/releases/release202/202.0/genomic_files_reps/gtdb_proteins_aa_reps_r202.tar.gz

2) Cluster sequences from all genomes at 99% identity level to remove redundancy and reduce database size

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
