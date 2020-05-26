## Aim of the project
The aim of this project is to reproduce the analyses from the a scientific article in order to familiarise with bioinformatics tools and methods commonly used when analysing data. We will be re-analysing their data in a similar way the authors did.

The chosen article is called "Metabolic Roles of Uncultivaded Bacterioplankton Lineages in the Northern Gulf of Mexico 'Dead Zone'" published on September 12 2017. This article talks about one of the largest 'dead zone' (marine region with low dissolved oxygen concentrations) which is on the continental shelf of the northern Gulf of Mexico. The goal of this article is to determine the metabolic roles of cosmopolitan bacterioplankton lineages that have eluded cultivation.
## Type of analyses to perform
The main analyses included in this paper are:
* Metagenome assembly
* Binning
* Quality check of assembly and bins (Assembly evaluation)
* Functional annotation
* Basic phylogenetic placement of bins
* Reads preprocessing: trimming + quality check (before and after)
* Analysis of activity (expression level) of different bins

| Step | Analysis | Software | Running Time | Data in | Data out |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | Reads preprocessing | Trimmomatic | | | |
| 2 | Reads Quality Control | Fast QC | ~15 min (UPPMAX) | fastq | HTML report (not changing any data) |
| 3 | Metagenome assembly | Megahit | ~6 hours (2 cores) | fastq | fasta |
| 4 | Binning | Metabat | <30 min (2 cores) | fasta | fasta |
| 5 | Assembly evaluation | MetaQuast | ~45 minutes (2 cores) | fasta | report-files |
| 6 | Binning evaluation | CheckM | ~2 hours (2 cores) | fasta | report-files |
| 7 | Functional annotation | Prokka | ~1 hours (2 cores) | fasta | Annotations in GFF3 format + other standards-compliant output files |
| 8 | Mapping/Aligner | BWA | ~ 4-6 h (2 cores) | fasta/fastq | Alignment in SAM format. |
| 9 | Read counting | HTSeq | | Aligned reads (SAM) + .gff file | Table |
| 10 | Basic phylogenetic placement to bins | PhyloPhlan | ~6 hours (2 cores) | genome file + multifasta (.faa) | Newick tree file + PhyloXML file |


**Schema of the project plan:**
![](https://github.com/Cam-eraaa/Genome_Analysis_Paper_4/blob/master/images/project_plan_schema_2.png)

## Time frame of the project
Deadlines:
| Day | Metagenomics | Steps |
| :-: | :-: | :-: |
| 30/03 | Project Plan | |
| 17/4 | Assembly | 1, 2, 3 |
| 23/4 | Binning | 4, 5 |
| 29/4 | Bin quality assessment + annotation | 6, 7 |
| 5/5 | RNA Mapping | 8, 9 |
| 8/5 | Phylogeny | 10 |

## Type of data
Here we will mainly be handling sequence data. In the article they say that "DNA and RNA were sequenced separately [...] with Illumina HiSeq 2000 chemistry to generate 100bp". However due to the fact that the dataset is too big to run analyses in a realistic time, we are here working with a subset. We will therefore get slightly different results compared to the initial study, the running time will also be reduced thanks to this.

In the original study, they worked on 6 samples from hypoxic (dissolved oxygen (DO) below 2mg/liter) and oxic environments from offshore of the region between Atchafalaya Bay and Terrebonne Bay. However as explained previously we can't use all the data they had, so we are working here with only 2 of their samples: D1 and D3.

Raw data:
* Trimmed DNA
  * Site-D1-DNA (SRR4342129) -> Oxic
  * Site-D3-DNA (SRR4342133) -> Hypoxic
* Untrimmed RNA
  * Site-D1-RNA (SRR4342137) -> Oxic
  * Site-D3-RNA (SRR4342139) -> Hypoxic

In the original study, metagenomic binning recovered 20 genomes from seven uncultivated lineages:
* MGII
* SAR406
* SAR202
* Parcubacteria
* Peregrinibacteria
* PAUC34F
* ACD39

## Data organisation
Working with large sets of data requires good data organisation. Here we will store the metadata in a spreadsheet. Organising the working directory is also an important when working with large sets of data, it includes giving informative names, compressing the files (especially .fastq and .sam) and separating code and data. Here is the way this GitHub is organised:
```
genome_analysis_paper_4
├── analyses
│   ├── 1_assembly
│   │   └── 1_1_reads_quality_control
│   │       ├── DNA_trimmed
│   │       ├── RNA_trimmed
│   │       └── RNA_untrimmed
│   ├── 2_binning
│   │   └── 2_2_assembly_evaluation
│   │       ├── summary
│   │       ├── icarus.html
│   │       └── report.html
│   └── 5_read_counting
│       └── count_distribution.txt
├── code
│   ├── 1_0_trimmomatic.sh
│   ├── 1_1_bis_fastqc.sh
│   ├── 1_1_fastqc.sh
│   ├── 1_2_megahit.sh
│   ├── 2_1_metabah.sh
│   ├── 2_2_metaquast.sh
│   ├── 3_1_checkm.sh
│   ├── 3_2_prokka.sh
│   ├── 4_BWA.sh
│   ├── 5_Htseq.sh
│   ├── 5_bis_expr_count.py
│   ├── 5_bis_sort_count.sh
│   └── 6_phylophlan.sh
├── images
└── data
    ├── metadata
    ├── raw_data
    └── trimmed_data
```