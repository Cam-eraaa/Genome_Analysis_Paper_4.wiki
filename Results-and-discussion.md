# Reads preprocessing
**1. How many reads have been discarded after trimming?**
| | SRR4342137 | SRR4342139 |
| - | -: | -: |
| Input Read Pairs | 1 304 686 | 1 213 040 |
| Both Surviving | 440 502 | 374 802 |
| Forward Only Surviving | 239 127 | 207 112 |
| Reverse Only Surviving | 51 367 | 37 121 |
| Dropped | 573690 | 594 005 |

**2. How can this affect your future analyses and results?**

**3. How is the quality of your data after trimming?**

**4. What do the LEADING, TRAILING and SLIDINGWINDOW options do?**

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

DNA trimmed:

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc_per_base_sequence_quality_plot_DNA_trimmed.png)

RNA untrimmed:

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc_per_base_sequence_quality_plot_RNA_untrimmed.png)

RNA trimmed:

![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/fastqc_per_base_sequence_quality_plot_RNA_trimmed.png)

**4. What can generate the issues you observe in your data? Can they cause any problems during subsequent analyses?**

# Metagenome assembly
**1. What information can you get from the plots and the reports given by the assembler (if you get any)?**

**2. What intermediate steps generate informative output about the assembly?**

**3. How many contains do you expect? How many do you obtain?**

**4. What is the difference between a ‘contig’ and a ‘unitig’?**

**5. What is the difference between a ‘contig’ and a ‘scaffold’?**

**6. What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small k-mer? And a big k-mer?**

**7. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

**8. How different do different assemblers perform for the same data?**

**9. Can you see any other letter apart from AGTC in your assembly? If so, what are those?**