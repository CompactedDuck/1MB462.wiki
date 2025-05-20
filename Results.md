## Read Preprocessing

Pre and post-trimming quality control reports for Illumina short reads that will be used in the hybrid genome assembly (Nanopore + Illumina)

### Pre-Trimming QC

[Paired End Illumina Reads 1](https://html-preview.github.io/?url=https://github.com/CompactedDuck/1MB462/blob/main/analysis/01_Preprocessing/01_PreTrimQC/E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html)

[Paired End Illumina Reads 2](https://html-preview.github.io/?url=https://github.com/CompactedDuck/1MB462/blob/main/analysis/01_Preprocessing/01_PreTrimQC/E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html)

These look mostly pretty good, no adapters, low levels of sequence duplication, good distribution of sequence length, and GC content is expected. The Q scores for the second file indicate that there is some loss of quality for some sequences toward the end of the reads, but this is to be expected for Illumina, and should be picked up by trimming.

### Post-Trimming QC

[Paired Reads 1](https://html-preview.github.io/?url=https://github.com/CompactedDuck/1MB462/blob/main/analysis/01_Preprocessing/02_PostTrimQC/E745-1_R1_paired_fastqc.html)

[Paired Reads 2](https://html-preview.github.io/?url=https://github.com/CompactedDuck/1MB462/blob/main/analysis/01_Preprocessing/02_PostTrimQC/E745-1_R2_paired_fastqc.html)

[Unpaired Reads 1](https://html-preview.github.io/?url=https://github.com/CompactedDuck/1MB462/blob/main/analysis/01_Preprocessing/02_PostTrimQC/E745-1_R1_unpaired_fastqc.html)

[Unpaired Reads 2](https://html-preview.github.io/?url=https://github.com/CompactedDuck/1MB462/blob/main/analysis/01_Preprocessing/02_PostTrimQC/E745-1_R2_unpaired_fastqc.html)

## QUAST Results
Summary statistics from the comparison of the PacBio (filename: e_faecium.contigs), and the Illumina + ONT hybrid assembly (filename: contigs) compared to the reference genome: https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_900447735.1/ 

Genome statistics | PacBio | Illumina + ONT
-- | -- | --
Genome fraction (%) | 88.886 | 88.896
Duplication ratio | 1.027 | 1.019
Largest alignment | 163404 | 121158
Total aligned length | 2433185 | 2413643
NGA50 | 43337 | 43042
LGA50 | 16 | 18

Misassemblies | PacBio | Illumina + ONT
-- | -- | --
Misassemblies | 130 | 101
Misassembled contigs length | 2792198 | 2427308

Mismatches| PacBio | Illumina + ONT
-- | -- | --
Mismatches per 100 kbp | 405.52 | 399.66
Indels per 100 kbp | 23.92 | 16.36
N's per 100 kbp | 0 | 0

Statistics without reference | PacBio | Illumina + ONT
-- | -- | --
Contigs | 10 | 18
Largest contig | 2762464 | 840748
Total length | 3105849 | 3135413
Total length (>= 1000 bp) | 3105849 | 3134894
Total length (>= 10000 bp) | 3097566 | 3113685
Total length (>= 50000 bp) | 2957484 | 3050171

Neither of these assemblies are perfect, but the PacBio assembly has a contig that roughly corresponds to the length of the _E. faecium_ genome, which is what we will use going forward.

## BLAST Results (Plasmids)
The PacBio Contig file contained 10 contigs of varying sizes (The first and largest of which is the bacterial chromosome). The remaining contigs were searched against the NCBI database using BLAST nt. 

Contig |Query Size| BLAST Result (E. faecium, strain E745)| Accession | Percent Identity | E. value 
---|---|---|---|---|---
Tig 2|195kb| Plasmid 1| [CP014530.1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014530.1?report=genbank&log$=nucltop&blast_rank=2&RID=0F2HSM6T013)| 99.79 | 0.0
Tig 3|30.5kb|Plasmid 5|[CP014534.1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014534.1?report=genbank&log$=nucltop&blast_rank=1&RID=0F4M8FWY016)| 99.75 | 0.0
Tig 4|14.7kb|Plasmid 1|[CP014530.1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014530.1?report=genbank&log$=nucltop&blast_rank=2&RID=0F2HSM6T013)| 98.39 | 0.0
Tig 5|40kb|Plasmid 2|[CP014531.1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014531.1?report=genbank&log$=nucltop&blast_rank=1&RID=0F5AGGB9013)| 99.98 | 0.0
Tig 6|15.4kb|Plasmid 3|[CP014532.1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014532.1?report=genbank&log$=nucltop&blast_rank=12&RID=0F5K3M83013)| 99.76 | 0.0
Tig 7|24.3kb|Plasmid 6|[CP014535.1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014535.1?report=genbank&log$=nucltop&blast_rank=2&RID=0F5UD215013)| 99.89| 0.0
Tig 8|4kb|Plasmid 6|[CP014535.1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014535.1?report=genbank&log$=nucltop&blast_rank=2&RID=0F5UD215013)| 99.89| 0.0
Tig 9|15kb|Plasmid 5|[CP014534.1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014534.1?report=genbank&log$=nucltop&blast_rank=1&RID=0F6ZT4DU016)| 99.76| 0.0
Tig 10|4.2kb|Plasmid 6|[CP014535.1](https://www.ncbi.nlm.nih.gov/nucleotide/CP014535.1?report=genbank&log$=nucltop&blast_rank=11&RID=0F73MVGR016)| 99.74| 0.0

Zhang et al. identified 6 plasmids, of which 5 were identified in this assembly. The missing plasmid (Plasmid 4) is of length approximately 17.2kb, and could possibly have been missed when sequencing, or perhaps assembled into another contig.
