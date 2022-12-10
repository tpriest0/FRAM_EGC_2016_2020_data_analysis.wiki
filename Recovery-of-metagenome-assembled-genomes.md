Metagenomes were generated for nine samples collected between the summer of 2016 - 2017 in the marginal ice zone of the Fram Strait. Samples consist of 1 L of seawater filtered on a 0.2 µm membrane filter. For more details about sample collection and DNA extraction, refer to the 'Materials and Methods' section of our paper.

****Sequencing of metagenomes****

Nine DNA samples were demultiplexed and sequenced on 2 x 8M SMRT Cells on a PacBio Sequel IIe platform. For each sample, between 0.9 - 2.5 Gbp of HiFi reads were generated.

### Metagenome assembly and binning pipeline

Each of the nine samples was processed individually for assembly and binning. The following steps were thus replicated for each metagenome. 

Metagenomic assembly was performed using metaflye v2.8 (conda installation) with the following command:

`for i in *.fasta ; do j=$( echo $i | sed 's/.fasta//' ) ; flye --pacbio-hifi ${i}.fasta --keep-haplotypes --hifi-error 0.01 --meta -t 20 -o ${j}_flye_output`

The assembly graphs were then manually inspected using Bandage. The assembly files were then filtered to remove small contigs and the names of contigs reformatted to prevent problems later, these steps were performed using a script from the Anvi'o package v7.1 (conda installed). The following command was used:

`for i in *.fasta ; do j=$( echo $i | sed 's/.fasta//' ) ; do mkdir ${j}_flye_output/anvio_pipeline ; anvi-script-reformat-fasta ${j}_flye_output/assembly.fasta -o ${j}_flye_output/anvio_pipeline/${j}_contigs.fa -l 10000 --simplify-names ; done`

To generate depth information for the binning programs, raw reads from all nine metagenomes were recruited to each of the filtered contig files using minimap2 v__ with the following command:

`for i in *.fasta ; do for j in *.fasta ; do k=$( echo $i | sed 's/.fasta//' ) ; minimap2 -ax map-hifi --MD --no-long-join --sam-hit-only -t 10 ${k}_flye_output/anvio_pipeline/${k}_contigs.fa ${j} > ${k}_flye_output/anvio_pipeline/${k}_contigs_${j}_mapped.sam ; done`

Mapped read files were reformatted and sorted with the following command:

`for i in *.fasta ; do j=$( echo $i | sed 's/.fasta//' ) ; do ${j}_flye_output/anvio_pipeline/${j}_contigs_${k}_mapped.sam




