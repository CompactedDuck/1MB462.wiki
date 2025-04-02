# Project Plan


|#|Step|Software|Input|Output|Estimated Time|Prerequisites|Deadline|
|-|-------|--------|-----|------|--------------|--------:|-------|
|1|Read Quality Control (PacBio)|FastQC||||||
|2|Read Quality Control (Nanopore)|FastQC||||||
|3|Read Preprocessing (Illumina)|Trimmomatic||||||
|4|Genome Assembly (PacBio)|Flye||||1||
|5|Genome Assembly (Illumina + Nanopore)|Spades||||2, 3||
|6|Assembly Evaluations ([^1])|QUAST, MUMmerplot||||4, 5||
|7||||||||

[^1]: Highest quality assembly will be used for the remainder of the project