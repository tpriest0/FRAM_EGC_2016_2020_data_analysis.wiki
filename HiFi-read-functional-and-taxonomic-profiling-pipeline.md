## Functional annotation script

**Databases used in functional annotation:**
> UniProtKB - release 02.2022 

> Pfam - entire Pfam hmm profile database obtained May 2022

> dbCAN - version 10

> CAZyDB - 2021

> MEROPS - version 12.1

> SulfAtlas - version 1.3

> TonB TIGRFAM profiles (TIGR01352, TIGR01776, TIGR01778, TIGR01779, TIGR01782, TIGR01783, TIGR01785, TIGR01786, TIGR02796, TIGR02797, TIGR02803, TIGR02804, TIGR02805, TIGR04056, TIGR04057)

> Transporter classification database (version from 20.08.2021)

> KEGG HMM database (version from April 2022)

### Step 1: Fraggenescane for gene prediction
Firstly, gene sequences will be predicted using fraggenescan (parameters complete=1 train=sanger_5) 

### Step 2: Gene annotation against UniProtKB database
A diamond blastp search is performed using the predicted gene sequences against the UniProtKB database.
- diamond blast search parameters: '--evalue 1E-10 --id 40 --query-cover 50 --sensitive'

### Step 3: Barrnap
Barrnap is used to predicted ribosomal protein gene sequences. In order to be applicable for all types of data, barrnap is run sequentially against the bacteria, archaea and eukarya kingdoms. Barrnap is run with default settings

### Step 4: Hmmsearch against the entire pfam database 
A hmmsearch is performed using gene sequences against the entire pfam database. 
- hmmsearch parameters: '--cut_ga'

The resulting hits are then further filtered to ensure a minimum query coverage of 40%. After applying this filtering step, the top domain hit per query is kept, based on lowest e-value and highest score. However, as sometimes there are multi-domain hits within a single query, in the final output table from the script, there is a column included which indicates the number of domain hits per query, so you can decide if you wish to further investigate these. 

### Step 5: Run Kofamscan to obtain KEGG orthologous gene annotations
Kofamscan is a software that will perform searches against HMM profiles of the KEGG orthologous gene families. The result will consist of KEGG gene identifiers (KO numbers) along with the gene family description. 
- Kofamscan parameters: '-E 0.0001 -f detail-tsv --report-unnanotated'

### Step 6: Hmmsearch against the Transporter Classification Database
The TCDB is the most comprehensive database for membrane transporters. The database is regularly updated and manually curated and contains 1701 transporter families - for this script the HMM profiles of each family are used. 
- hmmsearch parameters: '-E 1E-10'
The resulting hits are then further filtered to ensure a minimum query coverage of 40%. After applying this filtering step, the top domain hit per query is kept, based on lowest e-value and highest score.

### Step 7: CAZyme prediction using HMMscan against dbCAN database
The first CAZyme gene prediction is performed using HMMscan against the dbCAN database. The database file contains HMM profiles of CAZyme gene families, see the dbCAN website for more information about these.
-hmmscan parameters used: '-E 1E-15'
Once the output has been generated, it is provided to the hmmscan-parser.py script which then further filters based on a minimum query cover of 35%.

### Step 8: CAZyme prediction using blastp against CAZy database
At this stage, the predicted CAZyme gene sequences produced from the dbCAN search are then used in a diamond blastp search against the CAZydb. The reason for using the predictions by dbCAN is, the only reliable CAZyme predictions are made when the two databases agree and thus if they do not agree, we are not interested.
- diamond blast search parameters: '-E 1E-20 -k 1 --query-cover 50 --id 40 --sensitive' 

### Step 9: Prediction of TonB-dependent transporters using TIGRFAM HMM profiles
Although they were originally defined in 2014 (I think), the set of TIGRFAM HMM profiles for different TonB-dependent transporters are still one of the most accurate ways of identifying these genes. This step involves running a hmmscan against these HMM profiles
- hmmscan parameters: 'cut_ga'
The resulting hits are then further filtered to ensure an e-value <1E-5 and minimum query coverage of 40%. After applying this filtering step, the top domain hit per query is kept, based on lowest e-value and highest score.

### Step 10: Prediction of peptidases using the MEROPS database
MEROPS is a database specifically curated for peptidases. This step involves running a blastp search against the representative protein sequences from each peptidase family in the MEROPS database.
- diamond blast search parameters: '-E 1E-4 -k 1 --query-cover 50 --id 40 --sensitive'

### Step 11: Prediction of sulfatase genes using the SulfAtlas database 
SulfAtlas is a database specifically curated for sulfatase genes, although it contains other genes too. The search against this database is performed using diamond blastp.
- diamond blast parameters: '-k 1 --evalue 1e-5 --query-cover 50 --id 40 --sensitive' 