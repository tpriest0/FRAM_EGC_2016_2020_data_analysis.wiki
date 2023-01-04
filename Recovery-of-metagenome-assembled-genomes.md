Metagenomes were generated for nine samples collected between the summer of 2016 - 2017 in the marginal ice zone of the Fram Strait. Samples consist of 1 L of seawater filtered on a 0.2 µm membrane filter. For more details about sample collection and DNA extraction, refer to the 'Materials and Methods' section of our paper.

Nine DNA samples were demultiplexed and sequenced on 2 x 8M SMRT Cells on a PacBio Sequel II platform. For each sample, between 0.9 - 2.5 Gbp of HiFi reads were generated.

# Metagenome assembly and binning pipeline

Each of the nine samples was processed individually for assembly and binning. For many of the steps, files were run in parallel or sequentially using 'for loops' or GNU parallel. However, to ensure that the pipeline and steps are easy to follow, example commands to run on a single metagenome file will be shown.

### Assembly using MetaFlye

Metagenomic assembly was performed using metaflye v2.8 (conda installation) with the following command:

`flye --pacbio-hifi SAMPLE1.fasta --keep-haplotypes --hifi-error 0.01 --meta -t 20 -o SAMPLE1_flye_output`

The assembly graphs were manually inspected using Bandage. 

Small contigs were removed and the names of contigs reformatted using a script from the Anvi'o package v7.1 (conda installed) - https://anvio.org/ . The following command was used:

`anvi-script-reformat-fasta SAMPLE1_flye_output/assembly.fasta -o SAMPLE1_flye_output/SAMPLE1_contigs.fa -l 10000 --simplify-names`

The sample name was then added to the beginning of each contig (necessary for binning tool later on). Here, the letter 'Z' is being used as delimeter between sample name and contig name:

`for f in *output/*_contigs.fa; do sed -i "s/^>/>${f%.fa}Z/g" "${f}"; done`

The contig files were then concatenated into a single file that will be used throughout the rest of the binning pipeline:

`cat *output/*contigs,fa > complete_contigs.fa`

### Determining sequencing depth of contigs

To generate depth information for the binning programs, raw reads from all nine metagenomes were recruited to each of the filtered contig files using minimap2 v2.24 with the following command:

`for i in SAMPLE1 SAMPLE2 SAMPLE3 SAMPLE4 SAMPLE5 SAMPLE6 SAMPLE7 SAMPLE8 SAMPLE9 ; do minimap2 -ax map-hifi --MD --no-long-join --sam-hit-only -t 10 complete_contigs.fa ${i}.fasta > complete_contigs_${i}_mapped.sam ; done`

Mapped read files were converted from sam to bam format. 

`for i in *.sam ; do j=$( echo $i | sed 's/.sam//' ) ; samtools view -Sh -F 4 -b ${i} > ${j}.bam ; done`

Bamfiles were indexed and sorted using a script from Anvi'o (anvi-init-bam):

`for i in *.bam ; do j=$( echo $i | sed 's/.sam//' ) ; anvi-init-bam ${i} -o ${j}_sorted.bam -T 15 ; done`

Determining sequencing depth for contigs in each file using script from Metabat2 : 

`jgi_summarize_bam_contig_depths --outputDepth contig_depth.txt *sorted.bam`

### Generation of metagenomic bins

Metagenomic binning was performed using [Vamb](https://github.com/RasmussenLab/vamb) v3.0.2 in multisplit mode. 

Vamb was run three times, using different sets of parameters:

`vamb -l 32 -n 512 512 --outdir binning_output/version_1/ --fasta complete_contigs.fa --jgi contig_depth.txt -o Z --minfasta 200000`

`vamb -l 24 -n 384 384 --outdir binning_output/version_2/ --fasta complete_contigs.fa --jgi contig_depth.txt -o Z --minfasta 200000`

`vamb -l 40 -n 768 768 --outdir binning_output/version_3/ --fasta complete_contigs.fa --jgi contig_depth.txt -o Z --minfasta 200000`

### Quality filtering of metagenomic bins

The CheckM v1 tool was used to estimate the completeness and contamination of bins derived from the above-three binning steps using the following command:

`checkm lineage_wf -x fa -t 15 binning_output/version1/ binning_output/version1/checkm_output`

Bins with >50% completeness and <5% contamination were manually refined using the Anvi'o interactive interface

### Manual refinement of bins

In order to manually refine bins using Anvi'o interactive interface, several steps need to be completed first.

Step 1) Create anvi'o contigs database:

`anvi-gen-contigs-database -f complete_contigs.fa -o complete_contigs.db -T 15`

Step 2) Predict open reading frames and identify single copy genes on contigs:

`anvi-run-hmms -c complete_contigs.db -T 15`
`anvi-run-scg-taxonomy -c complete_contigs.db -T 15`

Step 3) Generate profile databases from each of the sorted bam files:






