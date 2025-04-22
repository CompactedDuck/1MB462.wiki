|Date|Notes|
|----|-----|
|07/04/25|Created basic file structure, including symbolic links to data|
||Wrote script for PacBio/Canu assembly and submitted job|
||Since FastQC has a very short time to execute for our data (Illumina), I requested a node and ran it from the command line, then copied the results to local storage in order to view the .html outputs. Reads look to be fairly high quality.|
||Consulted the oracles (DeepSeek + ChatGPT), who advised to run trimming on Illumina despite having high quality. Trimmomatic paired ~95% of the reads, and excluded a handful of unpaired and low quality reads|
||Wrote and submitted script for Illumina+ONT assembly, using SPAdes|
|10/04/25|SPAdes assembly was completed in 17 minutes, despite lab manual indicating it would take ~2.5 hours. I'll investigate the quality of the assembly and see if any rework is required. It's possible that the trimming parameters were overzealous.|
||Downloaded reference genome for E. faecium from NCBI https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_900447735.1/ to use for evaluating assembly|
||Wrote and submitted scripts for QUAST and MUMmerplot evaluation of assemblies. rsync'd results (images, .html, .pdf) locally|
||PacBio assembly seems to come out on top in terms of quality measures, although neither look too hot when compared to the reference genome; PacBio has one large contig that matches the result of the paper (chromosomal genome). Although maybe this is expected as it's a long read method|
||Still need to BLAST the remaining contigs from PacBio to identify plasmids|
|22/04/25|Back from Easter break. Started to run plasmid identification via blast search. The contig file was too long for NCBI blast (web based) and creating a local database would take too much storage, so I used SeqKit to split the contig file by header, and manually searched each one|

