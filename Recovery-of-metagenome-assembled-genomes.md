Metagenomes were generated for nine samples collected between the summer of 2016 - 2017 in the marginal ice zone of the Fram Strait. Samples consist of 1 L of seawater filtered on a 0.2 µm membrane filter. For more details about sample collection and DNA extraction, refer to the 'Materials and Methods' section of our paper.

****Sequencing of metagenomes****

Nine DNA samples were demultiplexed and sequenced on 2 x 8M SMRT Cells on a PacBio Sequel IIe platform. For each sample, between 0.9 - 2.5 Gbp of HiFi reads were generated.

### Metagenome assembly and binning pipeline

Each of the nine samples was processed individually for assembly and binning. The following steps were thus replicated for each metagenome. 

Metagenomic assembly was performed using metaflye v2.8 (conda installation) with the following command:

`flye --pacbio-hifi input.fasta --keep-haplotypes --hifi-error 0.01 --meta -t 20 -o flye_output`

To generate depth information for the binning programs, raw reads from all nine metagenomes were recruited to each of the generated assembled contigs files using minimap2 v__ with the following command:

`for i in sample_1_reads sample_2_reads sample_3_reads sample_4_reads sample_5_reads sample_6_reads sample_7_reads sample_8_reads sample_9_reads ; do minimap2 -ax map-hifi --MD --no-long-join --sam-hit-only -t 10 flye_output/assembly.fasta ${i}.fa > flye_output/mapped_reads/${i}_mapped.sam ; done`

Mapped read files were reformatted and converted to 



