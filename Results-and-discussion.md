# Reads preprocessing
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

# Reads quality control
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

This repartition of GC content is an issue because it doesn't follow a normal distribution.( Usually we could say that there is a risk that contamination occurred but here we have metadata so different organisms have different GC content.

# Metagenome assembly

**1. What intermediate steps generate informative output about the assembly?**


**2. How many contigs do you expect? How many do you obtain?**

The assembly performed in the article produced 28 080 contigs. In our assembly we obtained 319 942 contigs
```
$ grep -c ">" DNA_trimmed_SRR4342129/final.contigs.fa 
159938
```
```
grep -c ">" DNA_trimmed_SRR4342133/final.contigs.fa 
160004
```

**3. What is the difference between a ‘contig’ and a ‘unitig’? What is the difference between a ‘contig’ and a ‘scaffold’?**

According to Pacific Biosciences Hybrid Assembly Practical (https://www.nbic.nl/uploads/media/PacBio_Hybrid_Assembly_Practical.pdf):

>Contig: A maximal set of reads in a layout which in aggregate cover a contiguous interval.

>Unitig: A uniquely assembleable subset of overlapping fragments. A unitig is an assembly of fragments for which there are no competing choices in terms of internal overlaps.

>Scaffold: A maximal set of contigs in a layout that are connected together by mate-links.

**4. What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small k-mer? And a big k-mer?**

**5. Can you see any other letter apart from AGTC in your assembly? If so, what are those?**

# Assembly evaluation
| Genome statistics | final.contigs |
| - | - |
| Genome fraction (%) | 0.056 |
| Duplication ratio | 1.705 |
| Largest alignment  | 4113 |
| Total aligned length  | 37883 |
| **Statistics without reference** | |
| # contigs  | 178922 |
| # contigs (>= 0 bp) | 334965 |
| # contigs (>= 1000 bp) | 58160 |
| # contigs (>= 5000 bp) | 3685 |
| # contigs (>= 10000 bp) | 1049 |
| # contigs (>= 25000 bp) | 195 |
| # contigs (>= 50000 bp) | 54 |
| Largest contig | 256554 |
| Total length | 217954442 |
| Total length (>= 0 bp) | 278179987 |
| Total length (>= 1000 bp) | 135797101 |
| Total length (>= 5000 bp) | 39062069 |
| Total length (>= 10000 bp) | 21336537 |
| Total length (>= 25000 bp) | 9204742 |
| Total length (>= 50000 bp) | 4393864 |
| N50 | 1360 |
| N75 | 768 |
| L50 | 34954 |
| L75 | 89983 |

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

**1. What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**

**2. How does your assembly compare with the reference assembly? What can have caused the differences?**

**3. Why do you think your assembly is better/worse than the public one?**

**4. When running metaQuast for a metagenome, it may happen that very few contigsmap back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?**

# Binning

**1. Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?**

**2. Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.**

**3. Do the numbers add up? Is this expected? What does it mean?**

# Binning evaluation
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

**2. What is the difference between the estimates of “contamination” and “heterogeneity”?**

**3. How precise are the taxonomic ID’s you initially got?**

**4. Is it useful to have a rough ID of your assembled genome? Why?**

# Functional annotation

**1. What types of features are detected by the software? Which ones are more reliable a priori?**

**2. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

**3. Why is it more difficult to do the functional annotation in eukaryotic genomes?**

**4. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

**5. How can you evaluate the quality of the obtained functional annotation?**

**6. How comparable are the results obtained from two different structural annotation softwares?**