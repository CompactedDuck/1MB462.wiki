## Aims
This project is based off the article by Zhang et al. [RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9). _Enterococcus faecium_ is a commensal<sup>[1](#myfootnote1)</sup> bacteria found in the human gut, which can cause bloodstream infections in hospital patients (Zhang 2017). While the aim is not to recreate the study in full, the main goals are as follows:

* Assemble genomes for _E. faecium_ genome using both long read (PacBio) and hybrid (Illumina + Nanopore) methods
* Evaluate and analyse _E. faecium_ genome assemblies using multiple methods in order to identify the highest quality assembly
* Identify plasmids in _E. faecium_
* Use RNA-Seq data to determine differential gene expression for _E. faecium_ in human serum and rich medium

Time permitting, additional goals:
* BLAST search to identify antibacterial resistance markers in _E. faecium_
* Tn-Seq to identify essential genes for _E. faecium_ growth in human serum

## Methods
### Assembly and Evaluation
|Step|Process|Software|Input|Output|Estimated Time(H:MM)|Prerequisites|Target Completion Date|
|----|-------|--------|-----|------|-------------------:|------------:|----------------------|
|Preprocessing|Read Quality Control (PacBio)|FastQC|.fastq|.html|0:10||07/04/25|
|Preprocessing|Read Quality Control (Nanopore)|FastQC|.fastq|.html|0:10||07/04/25|
|Preprocessing|Read Quality Control (Illumina)|FastQC|.fastq|.html|0:10||07/04/25|
|Preprocessing|Read Preprocessing (Illumina)|Trimmomatic|.fastq|.fastq|0:50||07/04/25|
|Preprocessing|Trimmed Read Quality Control (Illumina)|FastQC|.fastq|.html|0:10||07/04/25|
|Assembly|Genome Assembly (PacBio)|Canu|.fastq|.fasta|4:30|Preprocessing|07/04/25|
|Assembly|Genome Assembly (Illumina + Nanopore)|Spades|.fastq|.fastq|2:00|Preprocessing|07/04/25|
|Assembly|Plasmid Identification||||0:30|Preprocessing|10/4/25|
|Annotation|Synteny Comparison|MUMmerplot|.fastq|.tsv, .txt, .html|0:30|Preprocessing|10/04/25|
|Assembly|Assembly Evaluations*|QUAST, MUMmerplot|.fastq|.tsv, .txt, .html|0:30|Preprocessing|10/4/25|

*Highest quality assembly to be used for the remainder of the project

### Annotation and Mapping
|Step|Process|Software|Input|Output|Estimated Time(H:MM)|Prerequisites|Target Completion Date|
|----|-------|--------|-----|------|-------------------:|------------:|---------------------:|
|Annotation|Annotation|Prokka|.fa|.gff|0:05|Assembly|25/04/25|
|Mapping|RNA Quality Control|FastQC|.fastq|.html|0:10|Annotation|02/05/25|
|Mapping|RNA Preprocessing|Trimmomatic|.fastq|.fastq|0:50|Annotation|02/05/25|
|Mapping|Trimmed RNA Quality Contol|FastQC|.fastq|.html|0:10|Annotation|02/05/25|
|Mapping|RNA Mapping|BWA|.fa|.sai|0:45|Annotation|09/05/25|


### Differential Expression
|Step|Process|Software|Input|Output|Estimated Time(H:MM)|Prerequisites|Target Completion Date|
|----|-------|--------|-----|------|-------------------:|------------:|---------------------:|
|Differential Expression|Indexing and Sorting|SAMtools|||0:10|Mapping|09/05/25|
|Differential Expression|Read Counting|Htseq|||7:00|Mapping|14/05/25|
|Differential Expression|Differential Expression|DESeq2|||Unknown|Mapping|21/05/25|

## Data Management
* **Maintain strict separation of code/scripts and data**
* Create and maintain a metadata file in .csv to document the source of raw data
* Each major step of the project (Preprocessing, Assembly, Annotation, Mapping, DE) to have a separate subfolder, where the results of the corresponding analyses are output to (maintaining segregation between raw and transformed data)
* Create a .gitignore file for data and intermediate outputs (.gz, .fastq, .sam, .bam)

##
<a name="myfootnote1">1</a>: Commensalism is a relationship between two species where one receives food or other benefits (in this case _E. faecium_) without harming or benefiting the other species