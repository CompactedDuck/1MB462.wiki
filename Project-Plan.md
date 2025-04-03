## Aims
* Assemble a high quality _E. faecium_ genome using both long read and hybrid methods
* Use RNA-Seq data to determine differential gene expression for _E. faecium_ in human serum and rich medium
* 

## Methods
### Assembly and Evaluation
|Step|Process|Software|Input|Output|Estimated Time(H:MM)|Prerequisites|Target Completion Date|
|----|-------|--------|-----|------|-------------------:|------------:|----------------------|
|1|Read Quality Control (PacBio)|FastQC|.fastq|.html|0:10||07/04/25|
|2|Read Quality Control (Nanopore)|FastQC|.fastq|.html|0:10||07/04/25|
|3|Read Preprocessing (Illumina)|Trimmomatic|.fastq|.fastq|0:50||07/04/25|
|4|Genome Assembly (PacBio)|Canu|.fastq|.fasta|4:30|1|07/04/25|
|5|Genome Assembly (Illumina + Nanopore)|Spades|.fastq|.fastq|2:00|2, 3|07/04/25|
|6|Assembly Evaluations*|QUAST, MUMmerplot|.fastq|.tsv, .txt, .html|0:30|4, 5|10/4/25|

*Highest quality assembly to be used for the remainder of the project

### Annotation and Mapping
|Step|Process|Software|Input|Output|Estimated Time(H:MM)|Prerequisites|Target Completion Date|
|----|-------|--------|-----|------|-------------------:|------------:|---------------------:|
|7|Annotation|Prokka|.fa|.gff|0:05|6|25/04/25|
|8|RNA Quality Control|FastQC|.fastq|.html|0:10|7|02/05/25|
|9|RNA Preprocessing|Trimmomatic|.fastq|.fastq|0:50|8|02/05/25|
|10|Trimmed RNA Quality Contol|FastQC|.fastq|.html|0:10|9|02/05/25|
|11|Alignment|BWA|.fa|.sai|0:45|10|09/05/25|
|12|Read Counting|Htseq|||7:00|11|14/05/25|
|13|Differential Expression|DESeq2|||Unknown|12|21/05/25|

## Data Management
* Maintain separation of code/scripts and data
* Output results from analysis to separate folder (maintain segregation between raw and transformed data)
* Create a .gitignore file for data and intermediate outputs (.gz, .fastq, .sam, .bam)