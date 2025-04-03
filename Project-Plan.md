## Aims
* Assemble a high quality _E. faecium_ genome using both long read and hybrid methods
* Use RNA-Seq data to determine differential gene expression for _E. faecium_ in human serum and rich medium
* 

## Methods
### Assembly and Evaluation
|Step|Process|Software|Input|Output|Estimated Time(H:MM)|Prerequisites|Target Completion Date|
|----|-------|--------|-----|------|-------------------:|------------:|----------------------|
|Preprocessing|Read Quality Control (PacBio)|FastQC|.fastq|.html|0:10||07/04/25|
|Preprocessing|Read Quality Control (Nanopore)|FastQC|.fastq|.html|0:10||07/04/25|
|Preprocessing|Read Preprocessing (Illumina)|Trimmomatic|.fastq|.fastq|0:50||07/04/25|
|Assembly|Genome Assembly (PacBio)|Canu|.fastq|.fasta|4:30|Preprocessing|07/04/25|
|Assembly|Genome Assembly (Illumina + Nanopore)|Spades|.fastq|.fastq|2:00|Preprocessing|07/04/25|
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
|Differential Expression|Indexing and Sorting|SAMtools|||0:10|Mapping|09/05/25|
|Differential Expression|Read Counting|Htseq|||7:00|Mapping|14/05/25|
|Differential Expression|Differential Expression|DESeq2|||Unknown|Mapping|21/05/25|

## Data Management
* **Maintain separation of code/scripts and data**
* Create and maintain a metadata file in .csv to document the source of raw data
* Each major step of the project (Preprocessing, Assembly, Annotation, Mapping, DE) to have a separate subfolder, where the results of the corresponding analyses are output to (maintaining segregation between raw and transformed data)
* Create a .gitignore file for data and intermediate outputs (.gz, .fastq, .sam, .bam)