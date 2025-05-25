|Date|Notes|
|----|-----|
|07/04/25|Created basic file structure, including symbolic links to data|
||Wrote script for PacBio/Canu assembly and submitted job|
||Since FastQC has a very short time to execute for our data (Illumina), I requested a node and ran it from the command line, then copied the results to local storage in order to view the .html outputs. Reads look to be fairly high quality.|
||Looked around online and the general advice is to run trimming on Illumina despite having high quality. Trimmomatic paired ~95% of the reads, and excluded a handful of unpaired and low quality reads|
||Wrote and submitted script for Illumina+ONT assembly, using SPAdes|
|10/04/25|SPAdes assembly was completed in 17 minutes, despite lab manual indicating it would take ~2.5 hours. I'll investigate the quality of the assembly and see if any rework is required. It's possible that the trimming parameters were overzealous.|
||Downloaded reference genome for E. faecium from NCBI https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_900447735.1/ to use for evaluating assembly|
||Wrote and submitted scripts for QUAST and MUMmerplot evaluation of assemblies. rsync'd results (images, .html, .pdf) locally|
||PacBio assembly seems to come out on top in terms of quality measures, although neither look too hot when compared to the reference genome; PacBio has one large contig that matches the result of the paper (chromosomal genome). This is probably expected as it's a long read method|
||Still need to BLAST the remaining contigs from PacBio to identify plasmids|
|22/04/25|Back from Easter break. Started to run plasmid identification via blast search. The contig file was too long for NCBI blast (web based) and creating a local database would take too much storage, so I used SeqKit to split the contig file by header, and manually searched each one|
||BLAST searching the smaller contigs found that they matched to 5/6 of the E745 plasmids. I assume Plasmid 4 was assembled into the chromosome or perhaps somewhere else|
||Scripted and ran Prokka to annotate our genome|
||Disaster! Looking at the headings for the contigs now, they say suggestCircular=No, it looks like Canu has assembled the contigs as linear sequences. I'm worried that this could cause issues with annotation. I wonder if this means I have to do the assembly, evaluation and annotation again...|
|23/04/25|Found a software called [Circlator](https://github.com/sanger-pathogens/circlator/wiki) which circularises genomes using an assembly and corrected reads. Fingers crossed that fixes the assembly|
|25/04/25|Circlator only circularised 2/10 of the contigs. Asked the TA and she said that a circular assembly is not too important for the downstream analysis. I have a feeling it will mess up any synteny comparisons, though.|
||Downloaded [E. faecalis reference genome](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000393015.1/) from NCBI for synteny comparison. Graph looks pretty rubbish. Starting to think that the issues could have been caused by the genome size given to the canu assembler. I used the approximate chromosomal genome size (~2.58Gbp), but we have another ~1Gbp of plasmids as well.|
||Will persist with using the PacBio/canu assembly as that at least as one good contig for the chromosomal genome and shows some conserved synteny with the reference genome|
|28/04/25|Ran FastQC on the provided RNA reads, they all look mostly okay. Wrote and submitted a script to run Trimmomatic on all of the RNA reads.|
|09/05/25|Back at it after a short break. Managed to run post trim QC. Looks very similar to pre-trim. Trimmomatic trimmed only trimmed ~0.05% of the provided reads. Will go ahead with the trimmed reads, although there's really not much in it.|
||Ran script to align RNA reads to genome. BWA produces SAM files (massive), so these haven't been kept. Files copied to the local storage of the working node. SAM converted to BAM and only the BAM and BAI files copied back to home directory. HTSeq accepts BAM, so should be fine.|
|10/05/25|Trying to run HTSeq, looks like there's some formatting issue with the feature .gff file. Quick google-fu suggests using gff tools to convert the .gff file to .gtf, did this on the command line.|
|11/05/25|Looks like the issue was that the .gff also included the fasta sequences. Grep'd to find where the fasta part started, then used head to send all of the lines above it to a new clean .gff|
|13/05/25|Zero matches from HTSeq. Looks like I forgot the -s parameter for strandedness. Here we go again.|
|14/05/25|_Habemus notitia!_ -s seemed to do the trick, and we now have RNAseq counts. Copying them locally and to do DESeq in R. Note to self: Add the resulting R script to the repo.|
|20/05/25|Crunch time! Wiki is due for submission at the end of the week, the analysis is mostly done in R, now comes the exciting part, writing the report...|
|23/05/25|It's done, and so am I. A few of the optional questions relate to mapping, and I discarded the .sam files to save space. I could open the .bams with samtools and try to get the answers, but I am not sure if I will have enough time in the next 60 minutes to do so.|
|25/05/25|Whoops! Just checked my grades and I've forgoten to add results from annotation! Luckily I have an opportunity to do so before presenting on Wednesday. Fixing today.|