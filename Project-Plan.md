# Project Plan


|Step|Process|Software|Input|Output|Estimated Time(H:MM)|Prerequisites|Deadline|
|----|-------|--------|-----|------|-------------------:|------------:|--------|
|1|Read Quality Control (PacBio)|FastQC|.fastq|.html|0:10|||
|2|Read Quality Control (Nanopore)|FastQC|.fastq|.html|0:10|||
|3|Read Preprocessing (Illumina)|Trimmomatic|.fastq|.fastq|0:50|||
|4|Genome Assembly (PacBio)|Canu|.fastq|.fasta|4:30|1||
|5|Genome Assembly (Illumina + Nanopore)|Spades|.fastq|.fastq|2:00|2, 3||
|6|Assembly Evaluations*|QUAST, MUMmerplot|.fastq|.tsv, .txt, .html|0:30|4, 5||
|7|Annotation|Prokka|.fa|.gff|0:05|6||

*Highest quality assembly will be used for the remainder of the project