## Aim of the project
The aim of this project is to reproduce the analyses from the a scientific article in order to familiarise with bioinformatics tools and methods commonly used when analysing data. We will be re-analysing their data in a similar way the authors did.

The chosen article is called "Metabolic Roles of Uncultivaded Bacterioplankton Lineages in the Northern Gulf of Mexico 'Dead Zone'" published on September 12 2017. This article talks about one of the largest 'dead zone' (marine region with low dissolved oxygen concentrations) which is on the continental shelf of the northern Gulf of Mexico. The goal of this article is to determine the metabolic roles of cosmopolitan becterioplankton lineages that have eluded cultivation.
## Type of analyses to perform
The main analyses included in this paper are:
* Metagenome assembly
* Binning
* Quality check of assembly and bins (Assembly evaluation)
* Functional annotation
* Basic phylogenetic placement of bins
* Reads preprocessing: trimming + quality check (before and after)
* Analysis of activity (expression level) of different bins

| Analysis | Software | Running Time | Data in | Data out |
| - | - | - | - | - |
| Reads Quality Control | Fast QC | ≈ 15 min (UPPMAX) | fastq | HTML report (not changing any data) |
| Metagenome assembly | Megahit | ≈ 6 hours (2 cores) | fastq | fasta |
| Assembly evaluation | Quast | ≈ 45 minutes (2 cores) | fasta | report-files |
| Binning | Metabat | <30 min (2 cores) | fasta | fasta |
| Binning evaluation | CheckM | ≈ 2 hours (2 cores) | fasta | report-files |
| Functional annotation | Prokka | ~1 hours (2 cores) | fasta | Annotations in GFF3 format + other standards-compliant output files |
| Basic phylogenetic placement to bins | PhyloPhlan | ~6 hours (2 cores) | genome file + multifasta (.faa) | Newick tree file + PhyloXML file |
| Reads preprocessing | Trimmomatic | | | |
| Mapping/Aligner | BWA | ~ 4-6 h (2 cores) | fasta/fastq | Alignment in SAM format. |
| Analyses of activity | DESeq2 (R library) | Variable | Alignment file + genomics features file (SAM and GFF3) |

Deadlines:
| Day | Metagenomics |
| - | - |
| 30/03 | Project Plan |
| 17/4 | Assembly |
| 23/4 | Binning |
| 29/4 | Bin quality assessment + annotation |
| 5/5 | RNA Mapping |
| 8/5 | Phylogeny |
## Time frame of the project

## Type of data

## Data organization