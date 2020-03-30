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

| Analysis | Type | Software | Running Time | Data in | Data out |
| - | - | - | - | - | - |
| Reads Quality Control | Illumina | Fast QC | ≈ 15 min (UPPMAX) | fastq | HTML report (not changing any data) |
| Metagenome assembly | Metagenomics | Megahit | ≈ 6 hours (2 cores) | fastq | fasta |
| Binning | Metagenomics | Metabat | <30 min (2 cores) | fasta | fasta |
| Quality check of assembly and bins | Fasta sequences | CheckM | ≈ 2 hours (2 cores) | fasta | report-files |
| Quality check of assembly and bins | Fasta sequences | Quast | ≈ 45 minutes (2 cores) | fasta | report-files |
| Functional annotation | Bacteria | Prokka | ~1 hours (2 cores) | fasta | Annotations in GFF3 format + other standards-compliant output files |
| Basic phylogenetic placement to bins | Protein sequences | PhyloPhlan | ~6 hours (2 cores) | genome file + multifasta (.faa) | Newick tree file + PhyloXML file |
| Reads preprocessing | Illumina | Trimmomatic | | | |
| Mapping/Aligner | (DNA &) Bacterial RNA | BWA | ~ 4-6 h (2 cores) | fasta/fastq | Alignment in SAM format. |
| Analyses of activity | | DESeq2 (R library) | Variable | Alignment file + genomics features file (SAM and GFF3) |




## Time frame of the project

## Type of data

## Data organization