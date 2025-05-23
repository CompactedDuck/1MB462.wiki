# Grade 4 Questions
## Reads quality control
**1. What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?**

A FASTQ file is a text file that stores sequences and their quality measures. Each sequence consists of 4 fields separated by line breaks;  
* First line beginning with the @ character and containing the sequence identifier or description
* Letters representing the raw sequence
* Third line beginning with the + character and _optionally_ containing the same identifier or description as line 1
* The quality measures for the sequence in the first one (ASCII characters)

If data is paired, there will be a second file with the reverse reads, containing the same headers in the same order.

**2. What is read preprocessing?**

Read preprocessing is the processing of "cleaning" raw reads to remove unwanted sequences (adapters, primers, polyA tails), remove low quality reads, or too short reads. This may result in some information loss, but can improve the speed and quality of assembly or further analysis.

**3. What parameters are of interest when looking into read quality?**

* Phred/Q Score: The probability of a base being called incorrectly, Q = -10 × log10(prob. of error). Quality per site usually degrades further along the sequence.
* Average quality per read: can identify if some reads are consistently quality
* GC content: If we have a reference genome, we would expect our reads to have a similar GC%. Large deviations can indicate contamination or technical issues
* Adapter content: Presence of adapters indicates trimming is required
* Read lengths: Different sequencing technologies have different expected read lengths. Differences from the expected read length can indicate DNA/RNA degradation.

## Genome and Metagenome Assembly
**4. What does it mean to assemble genomic reads and what should the output be?**

Assembling genomic reads is the process of combining overlapping reads to create contiguous fragments (contigs). The output should at the very least include a contig file in fasta format. Canu (used for this project) also provides a .report file, files containing corrected reads, and a file containing reads that could not be assembled  

**5. What information can you get from the plots and reports given by the assembler (if you get any)?**

The Canu .report file contains a histogram of read lengths, a histogram of k-mers for the raw and corrected reads, a summary of corrected reads, summary of overlaps, and a summary of contig lengths.

**6. What intermediate steps generate informative output about the assembly?**

Canu contains steps that correct and trim reads, the logs for these steps contain information about the reads.

**7. How many contigs do you expect? How many do you obtain?**

Usually, one contig is expected per chromosome. For most prokaryotes, we would expect one chromosome plus some number of plasmids, each of which should have a corresponding contig. The strain of _E. faecium_ in this project has 6 plasmids, so we would expect 7 contigs (6 from plasmids, 1 from the bacterial chromosome). We got 10.

**8. What are “contigs”, “unitigs” and “scaffolds”?**

* **Contigs** are contiguous lengths of DNA that are assembled from overlapping sequencing reads. 
* **Unitigs** are a subset of contigs, which are unambiguously assembled from the reads, they represent sequences where there is only one clear path in the assembly graph. In a De Bruijn graph they are the "maximal non-branching paths".
* **Scaffolds** us additional information (such as paired-end reads) to link together contigs that can't be merged directly. If contigs can't be merged but are known to be close to each other, they are joined by scaffolds.

**9. Do you expect the same result between different assemblers, for the same data?**

No, different assemblers use different algorithms, and have different ways of correcting reads and handling repeats. These can lead to different assemblers giving different results for the same data.

**10. What does it mean that coverage of a genome is 98% at depth of 40X?**

98% coverage means that 98% of the bases have been sequenced at least once. A depth of 40X means that each sequenced base has been covered 40 times. 

**11. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?**

Sometimes, if the assembler can't determine a base with high confidence or if there are conflicting bases in overlapping reads (due to heterozygosity, sequencing error, or low coverage) then an ambiguity code is used; the most common being N, which represents an unknown base. Other letters can also be used e.g. R represents a purine (A or G).

## Assembly evaluation
**12. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.**

* **Number of Contigs** - The number of contiguous sequences in the assembly. A high number of contigs indicates a more fragmented, lower quality assembly. When comparing two assemblies for the same organism, the one with fewer contigs is usually better.
* **N50** - The contig length such that using equal or longer contigs sum up to 50% of the bases in the assembly. A higher N50 indicates fewer, longer contigs and a higher quality assembly.
* **L50** - The count of smallest number of contigs whose length sum makes up 50% of genome size. A lower L50 means that fewer, longer contigs are needed to make up half of the assembly, idnicating a higher quality assembly 
* **BUSCO Score** - Benchmarking Universal Single-Copy Orthologs. Checking an assembly against the expected list of core genes for the species group it belongs to gives an indication of completeness. BUSCO reports the number of complete [C] (further split between single copies [S] and [D] duplicated), fragmented [F] and missing [M] genes. The presence of a high number of complete single copies genes indicates a good assembly. Conversely, low numbers of missing and fragmented genes also indicates a good assembly. High numbers of duplicated genes could indicate missassembly. 

**13. How does your assembly compare with the reference assembly? What could have caused the differences?**

My assembly does not compare so well with the reference assembly. This may be because, as I have just discovered, the reference genome I have been using is a different strain than the one used in the project. It could also be caused by differences in sequencing technology, trimming parameters or assemblers.

**14. Do you think your assembly is better/worse than the public one?**

I think my assembly is worse than the [public one](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA295268). The public assembly has 7 contigs, one for the chromosome and one for each plasmid. My assembly has 10 contigs, and it appears that my plasmid 4 was misassembled.

## Annotation
**18. What is the difference between structural and functional annotation?**

Structural annotation identifies the location and structure of genes and genomic elements (including exons, introns, transposable elements). Functional annotation identifies the biological function of genetic elements e.g. gene products.

**19. What types of features are detected by the software? Would you trust the prediction of some features over others and why?**

Prokka, used in this project, predicts protein coding genes and RNA genes in prokaryotes. I would generally trust the prediction of specific, common proteins over predictions of "hypothetical proteins".

**20. Why is it more difficult to do the functional annotation in eukaryotic genomes?**

It is difficult to do functional annotation in eukaryotic genomes because of the presence of introns, and alternate splicing. This means that even if an area of the genome contains an ORF, we cannot always tell what the resulting gene product (protein) will be without further analysis.

**21. How can you evaluate the quality of the obtained functional annotation?**

Use BUSCO to check if all expected genes are found in the annotation. Check annotations of interest agains reliable references. 

## Homology search
**22. What available variants of Blast+ are out there and what type of query/database do they use?**

There are several variants of Blast+ as described below

|Variant|Query|Database|Description|
|-------|-----|--------|-----------|
|blastn|Nucleotide|Nucleotides|Searches a nucleotide sequence against a nucleotide database| 
|blastp|Protein|Proteins|Searches a protein sequence against a protein database|
|blastx|Nucleotide|Proteins|Searches a translated nucleotide sequence against a protein database| 
|tblastn|Protein|Nucleotides|Searches a translated protein sequence against a nucleotide database| 

Browser based blast variants have a number of databases to chose from. E.g. when running blastn a user can search the core nucleotide database, Reference RNA Sequences database, RefSeq Genomes database, and so on. It is also possible to restrict a query to results from a particular species, and to download reference databases or create custom databases to use with command line blast.

**23. How relevant is the output format that you choose?**

I used browser-based blast to search for plasmids, the default results contained all of the information I required.

## Mapping
**25. What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?**

SAM (Sequence Alignment Map) files are text files which store information about how reads map to a reference. Each row corresponds to an individual read and the columns tell us the position the read maps to in the reference sequence, as well as other information such as the quality of the mapping, and any gaps (insertions or deletions) between the read and the reference.

BAM (Binary Alignment Map) files hold the same information as SAM files, but in a compressed binary format. While this means they are not human readable, they take up much less disk space than SAM files, which can be very "bulky".

**26. What percentage of your reads map back to your contigs? Why do you think that is?**



**27. What do you interpret from your read coverage differences across the genome?**



**28. Do you see big differences between replicates?**



## Read counting
**30. What is the distribution of the counts per gene (plot a histogram of read. counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?**

![image](https://github.com/user-attachments/assets/3592ef7e-c0e8-40d1-b30d-b496fc9aeea8)

The (truncated) histogram of gene counts in BH sample 1 would indicate that most genes are not expressed, or have very few transcripts. It is difficult to say if a gene with only one or two mapped transcripts is truly expressed. However, using a normalisation, e.g. converting counts to Transcripts Per Million, would allow a better comparison within samples. 

## Expression analyses
**31. If your expression results differ from those in the published article, why could it be?**

Our top 5 genes most expressed genes were the same as the published article. Variations could be caused by a number of factors. Including the way the RNA is collected from the samples, the library preparation, and if we are using multiple biological replicates, there can be random variation in the transcriptome for between cells or organisms.

**32. How do the different samples and replicates cluster together?**

PCA shows that the samples from the classes (BH, Serum) cluster tightly at the opposite ends of PC1 (PC1 explains 100% of variation). This would indicate that the BH samples are all very similar to each other, and the Serum samples are also similar to each other.

**33. How did you sort your differential expression results? Why?**

After filtering out genes with insignificant adjusted p-values, the results were sorted by log2FoldChange. 

**34. Do you need a normalization step? What would you normalize against? Does DESeq do it?**

Yes, a normalisation step is required. Because different samples can be sequenced at different depths, we need a way to measure the difference in expression levels caused by the samples themselves, not the sequencing. DESeq does this using a size factor, which is calculated for each sample, and is represents how "deeply" that sample was sequenced as compared to other samples.

# Grade 5 Questions
## Reads quality control
**1. How is the quality of your data?**

The FastQC reports for the paired end Illumina reads used in the SPAdes assembly indicate high read quality. FastQC found no adapter content, low levels of sequence duplication, good distribution of sequence length, epected GC content. The Q scores for the second file indicate that there is some loss of quality for some sequences toward the end of the reads, but this is to be expected for Illumina, and should be picked up by trimming.

**2. How important is read preprocessing for downstream analyses and why?**

Read preprocessing is **extremely** important for downstream analyses. Failure to remove adapter sequences (adapter contamination), or to remove low quality bases can lead to misassembles or fragmented assemblies. Trimming is also idempotent, that is, if a sequence is trimmed using a certain quality threshold, trimming again with the same parameters should not lead to any further information loss.

**3. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**

Fails can be caused by adapter contamination (Adapter Content), sample contamination (Per Sequence GC Content), poor library prep (Sequence Duplication Levels, Overrepresented Sequences) and more. These can all cause problems in subsequent analyses, contamination and low quality reads can lead to misassembles, and duplicated/overrepresented sequences can distort results in expression analyses.

## Reads preprocessing
**4. How many reads have been discarded after trimming?**

Paired end Illumina reads used in the SPAdes assembly

|Pre-trimming Sequences|Post-trimming Sequences|Number of reads discarded|
|----------------------|-----------------------|-------------------------|
|1666667|1594759|71908|

**5. How can this affect your future analyses and results?**

In general, trimming represents a loss of information, so subsequent analyses (assembly, mapping) will have less information to work with, which could mean some discoveries are missed. However, the idea of trimming (beyond removing adapters) is to remove low quality bases/sequences, which should mean further analyses are more accurate. Good trimming is about keeping as much information as possible, while ensuring that we can trust the results of further analyses. 

**6. How is the quality of your data after trimming?**

The quality looks good after trimming, and there is an improvement in the Q score distributions at the end of the reads in the second file. There are FastQC warnings for sequence length distribution, which were not present before. This is caused by the trimming low quality bases from the ends of the reads, reduces their length. Therefore, after trimming the reads are no longer of uniform length, although most are still the original length.

**7. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**

I used the following parameters:

LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15

After looking online, these seemed to be reasonable default parameters. Since the supplied reads were generally of high quality, and there weren't too many poor quality reads at the ends of sequences, I think the leading and trailing parameters were reasonable but I could have probably raised the quality threshold for the sliding window to 20 without losing too many more reads.

## Genome and Metagenome Assembly
**8. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**

K-mers are are substrings of a uniform length (k), which are used to find overlaps and create contigs. Choosing small k-mers makes the assembly faster and reduces the effect of sequencing errors, but also makes it more difficult to resolve repeats. Large k-mers are better at resolving repeated regions, but require more computational resources. Increasing k-mer size also increases the chance that k-1 overlaps will not be found, leading to more contigs and a fragmented assembly.

**9. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

This step aligns all of the input sequences against each other to find overlaps, and then uses the overlaps to generate consensus sequences. With sufficient coverage, this can compensate for occasional sequencing errors.

## Annotation
**10. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

**11. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

When annotation software detects a large ORF that does not correspond to a protein in a database, it is annotated as a 'hypothetical protein'. That is, it has some features that could characterise a protein (start codon with sufficient space before a stop codon), but there is no evidence of a protein that corresponds to that sequence. 

To deal with this, if I had the time, I would use blast to try to find distantly related homologues, or use a domain homology search to try to identify conserved domains that may give some hints as to what family the protein belongs to.

## Homology search
**14. What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?**

For a given query result, the e-value is the number of hits that would be expected to be found by random chance in a database. The e-value is given by E = m x n/(2^(bitscore)), where m is the length of the query, and n is the total length (sum) of the all sequences in the database.

For a query result, the bitscore is the the required size of the database that would be large enough to contain the query sequence by random chance.

As a database's size increases, the probability of random matches increases, causing the e-value to increase. Database size has no effect on bitscore. The best blast matches should have low e-values and high bitscores.

## Mapping
**15. What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

Issues with mapping could be caused by issues with reads (sequencing errors, failure to remove adapters, low quality reads), but could also be caused by not using a splice-aware mapper. The presence of introns in eukaryotic genomes mean that mapping issues would be much more likely to occur due to splicing, especially if there is alternative splicing. 

**16. Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?**

Reads could come from non-coding RNAs. A low quality assembly that is missing some genes may also result in reads failing to map. Multimapping reads (from repeated regions or paralogs) may also be discarded by mappers meaning they "fail" to map. 

## Expression analyses
**17. What effect and implications does the p-value selection have on the expression results?**

The choice of p-value controls the rate of false positives in the expression analysis. A higher p-value means accepting more false positives, but reducing the number of false negatives. A lower p-value means accepting fewer false positives, but increasing the number of false negatives. Lower p-values will result in a smaller, more conservative list of expressed genes, but might result in missing some "truly" differentially expressed genes.

**18. What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?**

The q-value is the minimum false discovery rate. It functions like a p-value that has been adjusted for multiple testing. Since there are many "tests" being conducted in the DE analysis (one for each gene), the q-value should be used to determine if the result is significantly significant. 

**19. What would you do to increase the statistical power of your expression**

If I had the funds, I would increase the number of samples processed, by increasing the number of biological replicates. When doing so, it is important to ensure that the groups remain balance, and to design the sequencing experiment in such a way as to reduce batch effects (control for environmental factors when culturing cells, and randomise lanes for samples during sequencing).
