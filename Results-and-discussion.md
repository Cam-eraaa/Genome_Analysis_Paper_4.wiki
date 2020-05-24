# Reads preprocessing (Trimmomatic)

**1. How many reads have been discarded after trimming?**
| | SRR4342137 | SRR4342139 |
| - | -: | -: |
| Input Read Pairs | 1 304 686 | 1 213 040 |
| Both Surviving | 834 308 | 700 394 |
| Forward Only Surviving | 226 067 | 192 292 |
| Reverse Only Surviving | 6 193 | 4 582 |
| Dropped | 238 118 | 315 772 |

**2. How can this affect your future analyses and results?**

Trimming the RNA here is reducing the number of reads, which is reducing the coverage, however the quality of the data is increasing and this is going to improve the quality of the mapping.

**3. What do the LEADING, TRAILING and SLIDINGWINDOW options do?**

>LEADING: Cut bases off the start of a read, if below a threshold quality

>TRAILING: Cut bases off the end of a read, if below a threshold quality

>SLIDINGWINDOW: Performs a sliding window trimming approach. It starts scanning at the 5‟ end and clips the read once the average quality within the window falls below a threshold.

# Reads quality control (FastQC + MultiQC)
Example of fastq files (Untrimmed RNA):
```
$ zcat /proj/g2020008/4_Thrash_2017/RNA_untrimmed/SRR4342137.1.fastq.gz | head -n 4
@SRR4342137.1/1 MADRID:252:C5PKHACXX:7:1101:1450:2229 length=101
GTGANTTGACATGTTGGTATTGTTTCTTCTATGTGAAGAAAGGTCTAGAAGGTGCTTACATGTATGAACCAGATCATACTCAAATCAGAGGAATGATGAAA
+SRR4342137.1/1 MADRID:252:C5PKHACXX:7:1101:1450:2229 length=101
@@@D#2=BFHFGHAFHI?FHHIIEIIIIIIIIFFHIIGEHHGGBDGHIGIII?FFHHIIIII>FHGIIIIIIIHIGHHHGHHHFFFFDEEC@ACCCCCECC
```
```
$ zcat /proj/g2020008/4_Thrash_2017/RNA_untrimmed/SRR4342137.2.fastq.gz | head -n 4
@SRR4342137.1/2 MADRID:252:C5PKHACXX:7:1101:1450:2229 length=101
GCCAGTAATTTGCATAGAGTTTCCTGGAATTGGCCTTTCGGCTCTTAGAGTTTTCATCATTCCTCTGATTTGAGTATGATCTGGTTCATACATGTAAGCAC
+SRR4342137.1/2 MADRID:252:C5PKHACXX:7:1101:1450:2229 length=101
@CCFFDFFFHHHHGIJJIJIHIJIJJJJJGHIIJJIJJGIIJIIIJIJIIDGHIH>GIDGIJJJJJJHIJIGIJGIIJHHHGHHFDEFFFFEEEEEEEDDD
```
**1. What is the structure of a fastq file?**

A FastQ file has 4 lines per sequence:
The first line starts with a "@" and is followed by the name of the sequence, the second line is the sequence, the thirds line starts with a "+" and is followed by possibly the name of the sequence again with a description and the fourth line encodes the quality of the sequence in line 2.

**2. How is the quality of the data stored in the fastq file? How are paired reads identified?**

For each letter of the sequence in line two, there is a symbol that assesses the quality of the sequence prediction in line 4.

In order to identify paired reads, the identifier line will be modified accordingly. Here _@SRR4342137.1/1_ and _@SRR4342137.1/2_ are the beginning of the identifiers for the two paired reads.

**3. How is the quality of your data?**

_DNA trimmed_:

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc_per_base_sequence_quality_plot_DNA_trimmed.png)
![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc-status-check-heatmap_DNA_trimmed.png)

_RNA untrimmed_:

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc_per_base_sequence_quality_plot_RNA_untrimmed.png)
![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc-status-check-heatmap_RNA_untrimmed.png)

_RNA trimmed_:

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc_per_base_sequence_quality_plot_RNA_trimmed_2.png)
![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc-status-check-heatmap_RNA_trimmed_2.png)

_FastQC mean quality scores_: We can note here that the trimmed DNA has quite good quality of reads, however untrimmed RNA has several reads with poor quality (represented in red in the plot). This is why trimming the RNA had to be done (using Trimmomatic) in order to increase the quality of the reads. And it was successful, when looking at the plot for trimmed RNA, the remaining reads are of much better quality.

_FastQC status check_: We can see here that there are several issues in the data, for example the trimmed DNA has poor per sequence GC content and the untrimmed RNA has also a lot of problems but they were seemingly solved when we trimmed the RNA.

**4. What can generate the issues you observe in your data? Can they cause any problems during subsequent analyses?**

_DNA trimmed per sequence GC content_:

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc_per_sequence_gc_content_plot.png)

This repartition of GC content is an issue because it doesn't follow a normal distribution. Usually we could say that there is a risk that contamination occurred but here we have metadata so different organisms have different GC content.

# Metagenome assembly (Megahit)

**1. What information can you get from the plots and reports given by the assembler?**

We don't get any plot or report from Megahit, however we get some statistics in the output:

```
--- [STAT] 334965 contigs, total 278179987 bp, min 200 bp, max 256554 bp, avg 830 bp, N50 965 bp
```

**2. What intermediate steps generate informative output about the assembly?**


**3. How many contigs do you expect? How many do you obtain?**

The assembly performed in the article produced 28 080 contigs that are larger than 3kbp. However we can't expect that many contigs larger than 3kbp because we are starting off with a smaller subset of reads (413 094 662 DNA reads in the original study and 104 015 617 unique DNA reads in our subset). That is almost 4 times smaller, which means the coverage is reduced and therefore we are supposed to get less contigs longer than 3kbp.

```
$ path=/home/camil/private/Genome_Analysis_Paper_4/analyses/1_assembly/1_2_metagenome_assembly

$ grep -c ">" ${path}/final.contigs.fa 
334965

$ cat ${path}/final.contigs.fa | grep -v ">" | awk 'length($0) > 3000' | wc -l
9195
```

After running those commands, we obtain a total number of contigs of 334 965 and then 9 195 contigs bigger than 3kbp. Those numbers seem consistent with our 'estimation'.

**4. What is the difference between a ‘contig’ and a ‘unitig’? What is the difference between a ‘contig’ and a ‘scaffold’?**

According to Pacific Biosciences Hybrid Assembly Practical ([https://www.nbic.nl/uploads/media/PacBio_Hybrid_Assembly_Practical.pdf](https://www.nbic.nl/uploads/media/PacBio_Hybrid_Assembly_Practical.pdf)):

>Contig: A maximal set of reads in a layout which in aggregate cover a contiguous interval.

>Unitig: A uniquely assembleable subset of overlapping fragments. A unitig is an assembly of fragments for which there are no competing choices in terms of internal overlaps.

>Scaffold: A maximal set of contigs in a layout that are connected together by mate-links.

**5. What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small k-mer? And a big k-mer?**

k-mers are all the sub-chains of k length contained in a character chain. The benefit of small k-mers is that it increases the chances of all the k-mers to overlap (better for the Brujin graph), however it also a problem because if they are too small, the Brujin graph will have too many complicated paths. On the other end, having big k-mers has the benefit of having less paths in the graph, the construction of the genome will be easier, but the problem is that it increases the risk of k-mers not overlapping and therefore lead to a smaller number of contigs. Knowing that in the paper they chose a minimum size of k-mer of 65 and a maximum size of k-mer of 105, I chose the same for my assembly.

**6. Can you see any other letter apart from AGTC in your assembly? If so, what are those?**

In order to find out wether there are any other letter apart from AGTC, we run the grep command by excluding every identifier line (with -v ">") and then count any line that is not entirely made of AGTC letters. The result indicates that there are no other letter apart from AGTC in the assembly

```
cat final.contigs.fa | grep -v ">" | grep -c "[^AGTC]"
0
```

# Assembly evaluation (MetaQuast)
| Genome statistics | final.contigs |
| - | - |
| Genome fraction (%) | 0.056 |
| Duplication ratio | 1.705 |
| Largest alignment  | 4 113 |
| Total aligned length  | 37 883 |
| **Statistics without reference** | |
| # contigs  | 178 922 |
| # contigs (>= 0 bp) | 334 965 |
| # contigs (>= 1000 bp) | 58 160 |
| # contigs (>= 5000 bp) | 3 685 |
| # contigs (>= 10000 bp) | 1 049 |
| # contigs (>= 25000 bp) | 195 |
| # contigs (>= 50000 bp) | 54 |
| Largest contig | 256 554 |
| Total length | 217 954 442 |
| Total length (>= 0 bp) | 278 179 987 |
| Total length (>= 1000 bp) | 135 797 101 |
| Total length (>= 5000 bp) | 39 062 069 |
| Total length (>= 10000 bp) | 21 336 537 |
| Total length (>= 25000 bp) | 9 204 742 |
| Total length (>= 50000 bp) | 4 393 864 |
| N50 | 1 360 |
| N75 | 768 |
| L50 | 34 954 |
| L75 | 89 983 |

| Reference | # contigs | GC % |
| - | - | - |
| Luminiphilus_syltensis_NOR5-1B | 37 | 56.74 |
| Lutimaribacter_pacificus | 21 | 65.23 |
| Ilumatobacter_fluminis | 17 | 68.59 |
| Roseobacter_sp._SK209-2-6 | 17 | 57.02 |
| gamma_proteobacterium_SCGC_AB-629-P17 | 17 | 38.87 |
| Leisingera_methylohalidivorans_DSM_14336 | 16 | 62.33 |
| Ilumatobacter_nonamiensis_YM16-303 | 14 | 66.99 |
| Thioalkalivibrio_sulfidiphilus_HL-EbGr7 | 12 | 65.06 |
| Oceanicola_granulosus_HTCC2516 | 10 | 70.41 |
| Psychroserpens_sp._PAMC_27130 | 10 | 32.71 |
| Flavobacterium_subsaxonicum_WB_4.1-42___DSM_21790 | 8 | 41.62 |
| Spongiibacter_tropicus_DSM_19543 | 8 | 57.28 |
| Coraliomargarita_akajimensis_DSM_45221 | 7 | 53.6 |
| Psychrobacter_sp._PRwf-1 | 7 | 44.84 |
| Vibrio_proteolyticus_NBRC_13287 | 7 | 50.01 |
| Planctomyces_maris_DSM_8797 | 5 | 50.45 |
| Shewanella_amazonensis_SB2B | 5 | 53.59 |
| Aminobacter_sp._J41 | 4 | 63.34 |
| Syntrophus_aciditrophicus | 2 | 51.46 |
| Photobacterium_halotolerans | 2 | 50.91 |
| Oceanibaculum_pacificum | 1 | 65.69 |
| not_aligned | 178718 | |

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/analyses/2_2_assembly_evaluation/summary/PDF/Largest_Alignment.png)

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/analyses/2_2_assembly_evaluation/summary/PDF/Largest_Contig.png)

**1. What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**

N50 is a statistic that means that 50% of the assembly is contained in contigs or scaffolds equal to or larger than this value
N75 and N90 are the same as N50 except the percentage of the statistic is respectively 75% and 90%. It helps evaluate the quality of the assembly because since we want a small number of contigs, the bigger N50 is, the better the quality of the assembly.

**2. How does your assembly compare with the reference assembly? What can have caused the differences?**



**3. Why do you think your assembly is better/worse than the public one?**

**4. When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?**

In our case here it is expected to have very few contigs mapping back to the reference genomes because we are using uncultivated data, which leads us into thinking that all the genomes present in our assembly are not necessarily into public databases yet. It doesn't necessarily mean our assembly is bad, but it seems biased because the majority of the reads are not identifiable.

# Binning (Metabat)

| Bin | # contigs |
| - | - |
| Bin 1 | 67 |
| Bin 2 | 259 |
| Bin 3 | 532 |
| Bin 4 | 42 |
| Bin 5 | 55 |
| Bin 6 | 83 |
| Bin 7 | 142 |
| Bin 8 | 112 |
| Bin 9 | 827 |
| Bin 10 | 1 232 |
| Bin 11 | 248 |
| Bin 12 | 526 |
| Bin 13 | 424 |
| Bin 14 | 258 |
| Bin 15 | 312 |
| Bin 16 | 378 |
| Bin 17 | 224 |
| Bin 18 | 263 |
| Bin 19 | 392 |
| Bin 20 | 291 |
| Bin 21 | 63 |
| Bin 22 | 338 |
| Bin 23 | 327 |
| Bin 24 | 339 |
| Bin 25 | 3 017 |
| Bin 26 | 311 |
| Bin 27 | 445 |
| **Total** | 11 507 |

**1. Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?**

**2. Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins. Do the numbers add up? Is this expected? What does it mean?**

There are 178 922 contigs in the metagenome assembly and there are a total of 11 507 contigs in our bins. At first sight, the numbers don't add up. This is due to the procedures of dataset construction in Metabat where the minimum contig size is 2 500 bp with 31 overlapped bases.

```
$ cat ${path}/final.contigs.fa | grep -v ">" | awk 'length($0) > 2500' | wc -l
12615
```

Now if we look at the number of contigs larger than 2,5kbp, we get 12 615 contigs, which is already a much better result. We can now say that a big majority of the contigs are discarded because of their size. Then we can guess that the remaining discarded contigs were discarded because they didn't have enough overlapped bases.

# Binning evaluation (CheckM)
| Bin Id | Marker lineage | Completeness | Contamination | Strain heterogeneity |
| - | - | - | - | - |
| bin_25 | root (UID1) | 100.00 | 776.64 | 4.44 |        
| bin_10 | root (UID1) | 100.00 | 198.44 | 46.22 |        
| bin_11 | k__Bacteria (UID2565) | 97.63 | 1.15 | 0.00 |        
| bin_5 | c__Gammaproteobacteria (UID4274) | 95.78 | 1.05 | 0.00 |        
| bin_17 | k__Bacteria (UID1453) | 94.36 | 3.56 | 30.00 |        
| bin_9 | k__Bacteria (UID2565) | 83.05 | 21.99 | 88.46 |        
| bin_4 | k__Bacteria (UID2495) | 82.42 | 0.00 | 0.00 |        
| bin_12 | k__Archaea (UID2) | 81.96 | 84.96 | 33.96 |        
| bin_14 | k__Bacteria (UID2495) | 80.67 | 1.40 | 75.00 |        
| bin_20 | k__Bacteria (UID3187) | 80.67 | 2.56 | 0.00 |        
| bin_3 | k__Bacteria (UID3187) | 76.80 | 45.21 | 11.90 |        
| bin_24 | k__Bacteria (UID2495) | 76.53 | 0.00 | 0.00 |        
| bin_13 | k__Bacteria (UID1453) | 76.49 | 16.32 | 50.00 |        
| bin_27 | k__Archaea (UID2) | 74.45 | 47.21 | 52.44 |        
| bin_23 | o__Actinomycetales (UID1663) | 72.23 | 0.86 | 100.00 |       
| bin_1 | p__Euryarchaeota (UID3) | 71.60 | 1.60 | 50.00 |        
| bin_2 | p__Actinobacteria (UID1454) | 62.20 | 0.63 | 66.67 |        
| bin_16 | f__Rhodobacteraceae (UID3340) | 56.94 | 1.16 | 66.67 |        
| bin_26 | k__Bacteria (UID1453) | 55.75 | 1.38 | 0.00 |        
| bin_22 | c__Gammaproteobacteria (UID4267) | 52.44 | 0.53 | 100.00 |       
| bin_19 | k__Bacteria (UID3187) | 49.18 | 0.84 | 100.00 |       
| bin_15 | k__Bacteria (UID203) | 47.15 | 13.17 | 10.53 |        
| bin_7 | p__Cyanobacteria (UID2143) | 28.03 | 0.03 | 0.00 |        
| bin_21 | k__Bacteria (UID203) | 20.06 | 0.00 | 0.00 |        
| bin_8 | k__Archaea (UID2) | 14.02 | 0.00 | 0.00 |        
| bin_18 | k__Bacteria (UID2565) | 12.88 | 0.00 | 0.00 |        
| bin_6 | root (UID1) | 0.00 | 0.00 | 0.00 |

**1. How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?**

According to the Computational Genomics Manual ([https://linsalrob.github.io/ComputationalGenomicsManual/CheckM/](https://linsalrob.github.io/ComputationalGenomicsManual/CheckM/)):
> The completeness is an estimate of the fraction of genes that are expected to be there which were actually found. The contamination is based on identifying the number of single copy genes, that should only be there once.

Here, CheckM estimates the completeness and the contamination of our genomes by "using marker genes that are specific to a genome's inferred lineage within a reference genome tree". ([https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4484387/](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4484387/))

It doesn't actually reflects the actual completeness and contamination of our genomes because, as mentioned before, CheckM uses reference genomes and here we're handling data that belonging to "microbial dark matter" which is not very well documented.

**2. What is the difference between the estimates of “contamination” and “heterogeneity”?**

**3. How precise are the taxonomic ID’s you initially got?**

It depends on the bin, some bins are only estimated at the phylum level (bacteria or archaea) and some are a bit more precise like bin 5 (c__Gammaproteobacteria).

**4. Is it useful to have a rough ID of your assembled genome? Why?**

It is always useful to have even a bare estimation of the assembled genome. First it can assure us that we are going in the good direction, if here the ID of our assembled genome was from anything else than bacteria or archaea, it could mean that there is a problem. It's also useful for further analysis when we want to cross the results and be assured that what we found is right.

# Functional annotation (Prokka)

**How many features of each kind are detected in your contigs? How many genes are annotated as ‘hypothetical protein’?**

| Bin    | Kingdom  | Contigs | Bases      | CDS    | tmRNA | tRNA | rRNA | Repeat region | Hypothetical proteins |
| ------ | -------- | ------- | ---------- | ------ | ----- | ---- | ---- | ------------- | --------------------- |
| Bin 1  | Archaea  | 67      | 1 390 802  | 1 186  | 0     | 40   | 1    | 0             | 634                   |
| Bin 2  | Bacteria | 259     | 1 151 514  | 1 281  | 0     | 34   | 0    | 0             | 574                   |
| Bin 3  | Bacteria | 532     | 2 388 850  | 2 275  | 2     | 30   | 1    | 0             | 901                   |
| Bin 4  | Bacteria | 42      | 1 677 445  | 1 515  | 1     | 36   | 1    | 0             | 585                   |
| Bin 5  | Bacteria | 55      | 2 467 564  | 2 416  | 1     | 36   | 0    | 1             | 815                   |
| Bin 6  | Bacteria | 83      | 256 895    | 227    | 0     | 1    | 0    | 0             | 143                   |
| Bin 7  | Bacteria | 142     | 554 606    | 690    | 0     | 11   | 0    | 0             | 346                   |
| Bin 8  | Archaea  | 112     | 403 782    | 377    | 0     | 12   | 0    | 0             | 243                   |
| Bin 9  | Bacteria | 827     | 4 004 155  | 3 575  | 1     | 53   | 1    | 0             | 2 010                 |
| Bin 10 | Bacteria | 1 232   | 6 719 941  | 6 770  | 1     | 88   | 1    | 0             | 2 412                 |
| Bin 11 | Bacteria | 248     | 3 735 587  | 2 907  | 1     | 52   | 2    | 0             | 1 337                 |
| Bin 12 | Archaea  | 526     | 2 575 051  | 3 080  | 0     | 39   | 0    | 0             | 1 743                 |
| Bin 13 | Bacteria | 424     | 2 324 282  | 2 374  | 0     | 32   | 0    | 0             | 1 044                 |
| Bin 14 | Bacteria | 258     | 1 599 620  | 1 486  | 0     | 37   | 1    | 0             | 622                   |
| Bin 15 | Bacteria | 312     | 1 257 634  | 1 319  | 0     | 22   | 1    | 0             | 601                   |
| Bin 16 | Bacteria | 378     | 1 631 292  | 1 545  | 1     | 9    | 0    | 0             | 463                   |
| Bin 17 | Bacteria | 224     | 1 781 722  | 1 716  | 1     | 31   | 6    | 0             | 514                   |
| Bin 18 | Bacteria | 263     | 922 515    | 755    | 0     | 8    | 0    | 0             | 441                   |
| Bin 19 | Bacteria | 392     | 1 458 852  | 1 411  | 0     | 11   | 0    | 0             | 637                   |
| Bin 20 | Bacteria | 291     | 2 644 130  | 2 416  | 1     | 32   | 0    | 2             | 951                   |
| Bin 21 | Bacteria | 63      | 726 218    | 704    | 0     | 12   | 0    | 0             | 261                   |
| Bin 22 | Bacteria | 338     | 1 582 332  | 1 545  | 0     | 8    | 0    | 0             | 646                   |
| Bin 23 | Bacteria | 327     | 2 065 543  | 1 990  | 0     | 39   | 1    | 0             | 885                   |
| Bin 24 | Bacteria | 339     | 2 028 291  | 1 821  | 0     | 29   | 0    | 0             | 832                   |
| Bin 25 | Bacteria | 3 017   | 13 968 701 | 14 164 | 11    | 267  | 4    | 1             | 5 440                 |
| Bin 26 | Bacteria | 311     | 1 425 117  | 1 384  | 1     | 25   | 0    | 0             | 455                   |
| Bin 27 | Archaea  | 445     | 1 857 991  | 1 607  | 0     | 37   | 0    | 1             | 910                   |

**1. What types of features are detected by the software? Which ones are more reliable a priori?**

Detected types of features in our analysis consist of contigs, bases, CDS, tmRNA, tRNA, rRNA and repeat region (represented in the previous table).

**2. Do you detect the same number of features as the authors? How do they differ?**

**3. Why is it more difficult to do the functional annotation in eukaryotic genomes?**

One of the reasons it is more difficult in eukaryotic genomes is because there introns/exons and alternative splicing.

**4. Hypothetical protein number: Why is that so? How would you tackle that problem?**

Here the number of hypothetical protein is quite high due to the fact that we are analysing proteins that belong to relatively unknown genomes and prokka compares the genes with datasets of sequences. A way to tackle that problem would be to change the e-value parameter in the command (by default the cut off is 1e-06), use another database or ideally analyse manually hypothetical protein that we are interested in (maybe the most expressed ones).

**5. How can you evaluate the quality of the obtained functional annotation?**

Ideally we could compare it to the one of another software in order to cross the results and estimate how reliable they are. Or we could also check the e-value of the proteins that were found, however here in our case it's not as reliable as if we were working on already existing genomes. Proteins or hypothetical proteins might have a low e-value simply because they belong to a genome that is not yet referenced.

**6. How comparable are the results obtained from two different structural annotation softwares?**

While the usage of two different structural annotation softwares is useful, in our case we couldn't exactly compare them. That's because we are not working on reference genomes and that means we can't use this third source to say one was better than the other.

# Mapping + Post mapping analyses (BWA + Samtools)

**1. What percentage of your reads map back to your contigs? Why do you think that is?**

| Bin    | SRR4342137 (Oxic) | % mapped | SRR4342139 (Hypoxic) | % mapped |
| ------ | ----------------- | -------- | -------------------- | -------- |
| Bin 1  | 6 534             | 0.39 %   | 6 385                | 0.46 %   |
| Bin 2  | 9 262             | 0.56 %   | 1 732                | 0.12 %   |
| Bin 3  | 5 015             | 0.30 %   | 9 573                | 0.68 %   |
| Bin 4  | 10 574            | 0.63 %   | 7 917                | 0.57 %   |
| Bin 5  | 10 937            | 0.66 %   | 6 433                | 0.46 %   |
| Bin 6  | 1 565             | 0.09 %   | 95                   | 0.01 %   |
| Bin 7  | 3 217             | 0.19 %   | 750                  | 0.05 %   |
| Bin 8  | 10                | 0.00 %   | 55                   | 0.00 %   |
| Bin 9  | 6 004             | 0.36 %   | 3 106                | 0.22 %   |
| Bin 10 | 22 376            | 1.34 %   | 16 110               | 1.15 %   |
| Bin 11 | 18 307            | 1.10 %   | 3 226                | 0.23 %   |
| Bin 12 | 105 444           | 6.32 %   | 137 624              | 9.28 %   |
| Bin 13 | 1 273             | 0.08 %   | 1 111                | 0.08 %   |
| Bin 14 | 12 665            | 0.76 %   | 8 692                | 0.62 %   |
| Bin 15 | 10 877            | 0.65 %   | 2 218                | 0.16 %   |
| Bin 16 | 4 641             | 0.28 %   | 2 566                | 0.18 %   |
| Bin 17 | 57 444            | 3.44 %   | 158 855              | 1.13 %   |
| Bin 18 | 1 635             | 0.10 %   | 673                  | 0.05 %   |
| Bin 19 | 8 146             | 0.49 %   | 8 644                | 0.62 %   |
| Bin 20 | 5 182             | 0.31 %   | 14 258               | 1.02 %   |
| Bin 21 | 1 165             | 0.07 %   | 954                  | 0.07 %   |
| Bin 22 | 792               | 0.05 %   | 837                  | 0.06 %   |
| Bin 23 | 17 395            | 1.04 %   | 5 652                | 0.37 %   |
| Bin 24 | 662               | 0.04 %   | 2 958                | 0.21 %   |
| Bin 25 | 250 951           | 15.04 %  | 169 753              | 12.12 %  |
| Bin 26 | 2 298             | 0.14 %   | 646                  | 0.05 %   |
| Bin 27 | 7 922             | 0.47 %   | 5 064                | 0.36 %   |

**2. What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

mRNA is the product of transcription of DNA. It is mainly composed of:
* Coding regions (CDS)
* Untralsated regions (5' UTR and 3' UTR)
* Poly A tail (in 3')

Out of those three components, only the coding region and untranslated regions come from the DNA and the remaining poly A tail is added. Since the poly A tail doesn't come from DNA, it can't be mapped to it if a part of this tail is in the read. This is an issue that can happen in both prokaryotes and eukaryotes. 

Another issue in both prokaryotes and eukaryotes is repeated sequences. Some reads can map back more than once on the genome because of repeated sequences, BWA's strategy to this challenge is that repetitive hits are randomly chosen to avoid over-expression when read counting. While this is not a problem for the mapping in itself, this can cause some issues later when read counting because some reads will be mapped to repetitive sequences in the wrong genes and they could be considered as expressed genes when in reality they are not or not as much.

Eukaryotes have an additional issue that can cause more problems: introns/exons. Since introns are part of the DNA that is not found in mRNA, some reads from mRNA that contain information from 2 exons will likely not be mapped correctly.

**3. What percentage of reads map to genes?**

**4. How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?**

**5. What do you interpret from your read coverage differences across the genome?**

Differences in coverage across one genome come from the fact that some genes are more expressed than others and therefore have more coverage than the others. When we look at the differences across several genomes it might come from the fact that one organism might be more present than some others.

**6. What is the structure of a SAM file, and how does it relate to a BAM file?**

# Read counting (Htseq)

**1. What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

Here is a link for more results on the count distribution: [Results](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/analyses/5_read_counting/count_distribution.txt)


This table counts the number of genes expressed once or more:
|                      | Expressed Genes | Not Expressed Genes |
| -------------------- | --------------- | ------------------- |
| SRR4342137 (Oxic)    | 6917 (22.6%)    | 23447 (77.4%)       |
| SRR4342139 (Hypoxic) | 7877 (25.9%)    | 22487 (74.1%)       |

In average, ~25% of the genes are expressed in both Oxic and Hypoxic environment. However it depends on the bin, for example in both environments, the bin 12 genome has ~58% of expressed genes (expressed once or more). It also depends on what we call an expressed gene, where do we draw the line?

**2. In the metagenomics project, ​the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?**

# Phylogenetic placement (PhyloPhlan)

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/phylogenetic_tree.png)

**How precise are the taxonomic ID’s you got? How could you improve them? What are the implications of erroneous IDs to the analyses?**

The taxonomic IDs are more precise than the ones we've found in CheckM, but for some them, they were as precise as CheckM. In order to improve our results we could cross our results with the ones of other databases in order to get a better idea. However it is expected in our case that we won't be able to find the most precise taxonomic ID for all our bins. Erroneous IDs is a problem because we don't want to end up with wrong conclusions about organisms that might not even belong to this environment.

| Bin | Closest group/species | Predicted by CheckM |
| - | - | - |
| Bin 11 | Planctomycetia | k_Bacteria |
| Bin 5 | Gammaproteobacteria | c_Gammaproteobacteria |
| Bin 17 | Acidimicrobium ferrooxidans | k_Bacteria |
| Bin 9 | Planctomycetia | k_Bacteria |
| Bin 4 | Bacteroidetes/Chlorobi group | k_Bacteria |
| Bin 12 | Nitrosopumilus maritimus SCM1 | k_Archaea |
| Bin 14 | Bacteroidetes/Chlorobi group | k_Bacteria |
| Bin 20 | Bacteria | k_Bacteria |
| Bin 3 | Bacteria | k_Bacteria |
| Bin 24 | Bacteroidetes/Chlorobi group | k_Bacteria |
| Bin 13 | Acidimicrobium ferrooxidans | k_Bacteria |
| Bin 27 | Euryarchaeota | k_Archaea |
| Bin 23 | Actinobacteria | o_Actinomycetales |
| Bin 1 | Euryarchaeota | p_Euryarcheota |

Where to find the species behind the taxonomic ID: https://img.jgi.doe.gov/cgi-bin/w/main.cgi

Bin 11, 18, 9: Those 3 bins are closest to Pirellulales (Bacteria, PVC group, Planctomycetes, Planctomycetia)

Bin 12: Closest to Nitrosopumilus maritimus SCM1 (t641228499)

Bin 5: This bin seems to be a Gammaproteobacteria closest to Chromatiales and some unclassified Gammaproteobacteria, but is not as close to Methylococcales or Thiotrichales for example

Bin 17, 26, 13, 21: Closest to Acidimicrobium ferrooxidans ICP (t644736322)

Bin 4, 14, 24: Those bins seem to be close to the Bacteroidetes/Chlorobi group and the Candidatus Cloacimonetes

Bin 25: This bin seems to be a Bacteroidete and closer to Cytophagia or Flavobacteria (for example) compared to Bacteroidetes Order II. Incertae sedis

Bin 3, 20, 19, 6: Those bins seem to be coming from a phylum that is not yet existing in the NCBI database, according to our phylogenetic tree, they are closer to phylums like Proteobacteria, Chrysiogenetes or Deferribacteres

Bin 27, 1, 8: Those bins seem to be Archaea and probably more precisely Euryarchaeota

Bin 15, 23: Those bins seem to be Actinobacteria, they seem to differ to Propionibacteriales but are closer to other groups like Acidothermales or Glycomycetales