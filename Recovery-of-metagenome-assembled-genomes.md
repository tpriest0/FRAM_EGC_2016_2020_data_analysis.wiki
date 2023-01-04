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

The sample name was then added to the beginning of each contig (necessary for binning tool later on):

`for f in *output/*_contigs.fa; do sed -i "s/^>/>${f%.fa}_/g" "${f}"; done`

### Determining sequencing depth of contigs

To generate depth information for the binning programs, raw reads from all nine metagenomes were recruited to each of the filtered contig files using minimap2 v2.24 with the following command:

`for i in SAMPLE1 SAMPLE2 SAMPLE3 SAMPLE4 SAMPLE5 SAMPLE6 SAMPLE7 SAMPLE8 SAMPLE9 ; do minimap2 -ax map-hifi --MD --no-long-join --sam-hit-only -t 10 SAMPLE1_flye_output/SAMPLE1_contigs.fa ${i}.fasta > SAMPLE1_flye_output/SAMPLE1_${i}_mapped.sam ; done`

Mapped read files were converted from sam to bam format. 

`for i in *flye_output/*.sam ; do j=$( echo $i | sed 's/.sam//' ) ; samtools view -Sh -F 4 -b ${i} > ${j}.bam ; done`

Bamfiles were indexed and sorted using a script from Anvi'o (anvi-init-bam):

`for i in SAMPLE1_flye_output/*.bam ; do j=$( echo $i | sed 's/.sam//' ) ; anvi-init-bam ${i} -o ${j}_sorted.bam -T 15 ; done`

### Binning contigs

Metagenomic contigs from all nine assemblies were 




