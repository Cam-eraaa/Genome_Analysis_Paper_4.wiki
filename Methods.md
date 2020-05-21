# Reads preprocessing (Trimmomatic)

In our case here, the raw data given to us was trimmed DNA and untrimmed RNA. There is a need of trimming the RNA because we want to get rid of adapters that are attached to the ends of the sequences. We also want to get rid of the low quality reads.

Here we are using Trimmomatic to trim our RNA (SRR4342137 and SRR4342139), here is a [tutorial](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf).

Parameters:
* Paired-end mode (PE)
* phred33 quality score
* ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10
* LEADING:3
* TRAILING:3
* SLIDINGWINDOW:4:15 
* MINLEN:36

Example for SRR4342137:
```
output=/home/camil/private/trimmed_RNA
raw_RNA=/proj/g2020008/4_Thrash_2017/RNA_untrimmed

java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 -phred33 -trimlog \
${output}/trimlog_SRR4342137 \
${raw_RNA}/SRR4342137.1.fastq.gz ${raw_RNA}/SRR4342137.2.fastq.gz \
${output}/SRR4342137_1_paired.fastq.gz ${output}/SRR4342137_1_unpaired.fastq.gz \
${output}/SRR4342137_2_paired.fastq.gz ${output}/SRR4342137_2_unpaired.fastq.gz \
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 \
LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```

The output of Trimmomatic is a new set of reads (now trimmed) in .fastq format.

# Reads quality control (FastQC + MultiQC)

The quality assessment of the reads is essential if we want to be certain that our data is optimal and if not, we can run additional analyses to resolve the issue.

This quality control is made with a software called FastQC, here is a [tutorial](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/). Here no particular parameters are needed. Now the output of this software is spread across different folders, therefore we are using MultiQC to summarise this output in one single HTML report.

Example for trimmed DNA:
```
output=/home/camil/private/Genome_Analysis_Paper_4/analyses/1_assembly/1_1_reads_quality_control
raw_DNA=/proj/g2020008/4_Thrash_2017/DNA_trimmed

fastqc -o ${output}/DNA_trimmed ${raw_DNA}/*.fastq.gz
cd ${output}/DNA_trimmed
unzip '*.zip'
rm *.zip
multiqc .
```

# Metagenome assembly (Megahit)

Now that we are certain of our reads quality, we have to assemble them into contigs. Since we have bacterial genomes and short reads, we are expecting lost of contigs.

Here we are using Megahit to assemble our DNA reads into contigs, here is a [tutorial](https://github.com/voutcn/megahit).

Parameters (for advanced usage):
* --kmin-1pass
* --k-min 65
* --k-max 105
* --k-step 10

Example:
```
megahit --kmin-1pass --k-min 65 --k-max 105 --k-step 10 -1 /proj/g2020008/4_Thrash_2017/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz,/proj/g2020008/4_Thrash_2017/DNA_trimmed/SRR4342133_1.paired.trimmed.fastq.gz -2 /proj/g2020008/4_Thrash_2017/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz,/proj/g2020008/4_Thrash_2017/DNA_trimmed/SRR4342133_2.paired.trimmed.fastq.gz -o /home/camil/private/Genome_Analysis_Paper_4/analyses/1_assembly/1_2_metagenome_assembly/
```

# Assembly evaluation (MetaQuast)

# Binning (Metabat)

# Binning evaluation (CheckM)

# Functional annotation (Prokka)

# Mapping + Post mapping analyses (BWA + Samtools)

# Read counting (Htseq)

# Phylogenetic placement (PhyloPhlan)