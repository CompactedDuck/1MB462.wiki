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