**2018-03-28**
Started project plan.

**2018-03-29**
Continued project plan, got it approved.

Look at input/output formats for programs next, and start the first step.

**2018-04-02**
Elaborated on workflow, mainly input and output formats for the different steps.

**2018-04-10**
Sent the first batch script for the Canu assembly of PacBio reads. This will be finished tuesday 17/4 because of maintenance on Uppmax.

**2018-04-12**
Wrote more batch scripts. They all need specified input since that folder is unavailable for now, as well as proper module load commands.

**2018-04-19** Since the Uppmax downtime was longer than expected the Canu script started today. It will be finished 20/4.

Did FastQC quality control on the Illumina DNA reads. Since they had already been trimmed, the results looked good for both forward and reverse (1P and 2P) reads. The "kmer content" test failed, but that is an effect of the trimming that leads to low coverage in the end of reads, so this has no effect.

Since the Illumina reads have good quality I will skip Trimmomatic and additional quality testing for the DNA.

Did FastQC quality control on the trimmed and raw RNA data.

For all FastQC analyses I did not use the batch script, since the program only took a few minutes to run.

Started Trimmomatic on raw RNA reads.

**2018-04-25** Did FastQC quality control on my newly trimmed RNA sequences. The results were similar to the pre-trimmed reads I received.

Ran QUAST on canu assembly using command `/sw/apps/bioinfo/quast/4.5.4/rackham/bin/quast.py -R reference_scaffold06.fasta -o /home/emos8710/durian-analysis/analyses/07_quast_canu_assembly /home/emos8710/durian-analysis/analyses/01_canu_pacbio_DNA/durian_pacbio.contigs.fasta`

From the results of QUAST my assembly looks pretty bad(?) but I will correct it with the Illumina reads.

Did the BWA index in the `01_canu_pacbio_DNA` folder.

Ran the BWA alignment using a bash script.

**2018-04-27**
Converted the SAM output from BWA to BAM with command `samtools view -b illumina_to_pacbio_align.sam > illumina_to_pacbio_align.bam`.

Sorted the BAM file with command `samtools sort -T /home/emos8710/durian-analysis/analyses/09_bwa_DNA/temp/illumina_to_pacbio_align.sorted -o illumina_to_pacbio_align.sorted.bam illumina_to_pacbio_align.bam`.

Indexed the sorted BAM file with command `samtools index illumina_to_pacbio_align.sorted.bam`.

Started Pilon (with batch script) for correcting the Canu assembly with illumina reads.

**2018-04-30**
The Pilon script failed because it ran out of memory (30GB). Trying again with 40GB.

**2018-05-04**
Finally got Pilon to finish successfully, with 35GB memory and 6 cores.

Ran Quast on corrected assembly with both the article assembly and my previous Canu assembly as reference.

Used Bowtie2 to index the scaffold assembly from the article (my assembly is too bad for RNA mapping). Command: `bowtie2-build reference_scaffold06.fasta reference_scaffold06`.

Started Tophat for aligning the RNA reads.

**2018-05-07**
Tophat finished successfully. Used samtools to sort the .bam output.

Started Trinity with a batch script.

**2018-05-08**
The Trinity run got cancelled by Uppmax since the time ran out, restarted it with 15 h instead.

Downloaded proteins from _Arabidopsis thaliana_ for genome annotation. Cleaned up some large files from my storage.

**2018-05-14**
Started step 2 in the Maker pipeline. Made a backup of the directory before running `fathom genome.ann genome.dna -categorize 1000`

SNAP didn't work, so I only did the Augustus steps in the pipeline. The final results were moved into a directory in the data folder.

Started eggNOG online on the protein and transcript files from maker. Using DIAMOND search method and default options.

Removed the DNA sequence from the .gff output from Maker (Kept a backup though). Started HTSeq with a batch script.

**2018-05-16**
Extracted the Musang King RNA reads from the tophat alignment and separated them into leaf, root, stem and aril. Sorted by name. Ran HTSeq.

**2018-05-17**
Started differential analysis with DESeq2. I had to separate the counts from HTSeq into separate files for the different samples.

**2018-05-21**
Combined results from differential expression analysis with functional annotation.