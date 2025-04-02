# Project Plan


|#|Step|Software|Input|Output|Estimated Time (H:MM)|Prerequisites|Deadline|
|-|-------|--------|-----|------|-------------:|--------:|-------|
|1|Read Quality Control (PacBio)|FastQC|||0:10|||
|2|Read Quality Control (Nanopore)|FastQC|||0:10|||
|3|Read Preprocessing (Illumina)|Trimmomatic|||0:50|||
|4|Genome Assembly (PacBio)|Canu|||4:30|1||
|5|Genome Assembly (Illumina + Nanopore)|Spades|||2:00|2, 3||
|6|Assembly Evaluations [^1]|QUAST, MUMmerplot|||0:30|4, 5||
|7||||||||

[^1]: Highest quality assembly will be used for the remainder of the project