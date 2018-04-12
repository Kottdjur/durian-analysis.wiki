# The analyses
The project basically consists of two different parts:

* Draft genome assembly using PacBio reads corrected with Illumina reads.
* Transcriptomics and differential expression of different plant organs from two different cultivars.

After performing these analyses I evaluate and interpret the results, as well as compare my results to the article.

One thing to keep in mind when evaluating the assemblies is that I don't have the whole dataset as it would be too big, so the assemblies won't be complete.

## Basic analyses
These are the steps I have to do for my project.

1. Reads quality control and preprocessing.
1. Genome assembly of PacBio reads.
1. Correct assembly with Illumina reads.
1. Assembly quality assessment.
1. Structural and functional annotation.
1. Transcriptome assembly.
1. Differential expression analyses.
   * Read counting
   * Expression analyses
1. Biological interpretation of the results.

## Extra analyses
These are some possible extra analyses I could do.

* Assembly with different parameters.
* Assembly evaluation with more than one method.
* Deeper analyses of differential expression analyses, e.g. different comparisons.
* Homology and phylogenetic placement.

I'm leaning towards doing a phylogenetic analysis, since I'm interested in that.

## Things I can't do
* Map against reference genome and accompanying analyses.
* Do analyses on the whole genome, since it's too big.

## Analysis software
### Reads quality control and preprocessing
For quality control there is **FastQC** that checks the quality of short reads coming from high throughput sequencing pipelines. This could be used on the Illumina reads.

Since there is a lot of data most of it has already been preprocessed to save time. There is some RNA data that is untrimmed, and for that I can use **Trimmomatic**.

### Genome assembly of PacBio reads
**Canu** is a _de novo_ whole-genome shotgun (WGS) assembler designed for long-read technologies. In the article they try **Canu** as well, though they decide to go with a different program.

### Correct assembly with Illumina reads
First map the Illumina reads to the PacBio assembly using **BWA** and then use **Pilon** to improve the draft assembly. This is the same software used in the article.

### Assembly quality assessment
**QUAST** evaluates newly generated genome assemblies. It doesn't require a reference genome.

**MUMmerplot** generates a plot from an alignment of two different assemblies. This allows you to compare them and maybe see which is best.

### Transcriptome assembly
**Tophat** aligns the RNA-seq data to the genome. Use **Trinity** to assemble the transcriptome, use version 2.4.0 on Uppmax. 

The best option is to align the RNA-seq data to the assembled and corrected genome first, then assemble the transcriptome.

### Structural and functional annotation
Use **Maker2** for structural annotation, on Uppmax use version 3.00.1-beta. A similar software is used in the article.

For functional annotation use **eggNOGmapper** with some additional protein data from related species.

### Differential expression analyses
First use **HTSeq** (a Python package) to count reads that map on genomic features.

**DESeq2** (an R package) estimates variance-mean dependence in counted reads against gene features under different conditions and tests for differential expression.

Both of these programs were used in the article.

## Workflow and time plan
The analyses are listed in the order I should do them.

1. **Canu**    ~ _17 h (4 cores)_    Genome assembly.
   * Input: FASTA or FASTQ, zipped is fine. Parameter genomeSize must be set. onSuccess can be used to set a command that is executed when Canu finishes.
   * Output: .report file with the log. The primary assembly is in .contigs.fasta. See [tutorial](http://canu.readthedocs.io/en/latest/tutorial.html#outputs) for more.
1. **FastQC**    ~ _20 min per file_    Illumina DNA and RNA read quality control.
   * Input: FASTQ, .gz is fine. Run on Uppmax. See [tutorial](https://wiki.hpcc.msu.edu/display/Bioinfo/FastQC+Tutorial).
   * Output: Quality assessment.
1. **Trimmomatic**    ~ _50 min per file_    RNA, and possibly Illumina read trimming.
   * Input: FASTQ, .gz and .bz2 is fine. Find out if reads are paired or unpaired! Tutorial [here](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf).
   * Output: FASTQ, can be zipped with .gz.
1. **FastQC**    ~ _20 min per file_    Illumina RNA read quality control.
   * See previous info.
1. Convert Canu output to FASTA.
1. **QUAST**    ~ _1 h (2 cores)_    Genome assembly quality control.
   * Input: FASTA, .zip, .gz or .bz2 is fine. Can use a reference, such as the assembly from the paper. Run locally. Tutorial [here](http://quast.bioinf.spbau.ru/manual.html#sec2).
   * Output: Various formats. Make sure python matplotlib is installed for a pdf version.
1. **MUMmer**    Compare assembly to article assembly.
   * Input: FASTA. See tutorial [here](http://mummer.sourceforge.net/manual/#mummer). Run locally.
1. **MUMmerplot**    ~ _5 min (1 core)_    Convert MUMmer output to gnuplot script.
   * Input: The output from mummer. Run locally. Tutorial [here](http://mummer.sourceforge.net/manual/#mummerplot). Make sure gnuplot is installed!
   * Output: Gnuplot script.
1. **Gnuplot**    Visualise assembly similarity.
   * Input: Script from MUMmer plot.
1. **BWA**    ~ _5 h (2 cores)_    Align Illumina reads to PacBio assembly.
   * Input: FASTA for the initial index step. FASTQ for the Illumina reads, can handle paired or unpaired reads. Tutorial [here](http://bio-bwa.sourceforge.net/bwa.shtml).
   * Output: .sam
1. **Samtools**    Convert .sam to .bam
   * Input: .sam files from BWA.
   * Output: .bam
1. **Pilon**    ~ _30 min (2 cores)_    Correct genome assembly.
   * Input: PacBio assembly in FASTA format plus .bam files of sequences aligned to the assembly. Tutorial [here](https://github.com/broadinstitute/pilon/wiki).
   * Output: FASTA file of corrected assembly.
1. **QUAST, MUMmer, MUMmerplot, Gnuplot**    Compare to article assembly and previous assembly before correcting.
   * See previous use.
1. **Tophat**    ~ _5 h (2 cores)_    Align RNA-seq reads to genome.
   * Input: FASTA or FASTQ. Can be .gz. Tutorial [here](https://ccb.jhu.edu/software/tophat/manual.shtml#toph).
   * Output: accepted_hits.bam with the alignments.
1. **Trinity**    ~ _5,5 h (4 cores)_    Assemble transcriptome.
   * Input: .bam. Tutorial [here](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Running-Trinity) and [here](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Genome-Guided-Trinity-Transcriptome-Assembly) for the specifics of a reference genome guided run.
   * Output: FASTA.
1. **Maker2**    ~ _12 h (4 cores)_    Structural annotation.
   * Input: Genome assembly in FASTA, RNA assembly in FASTA, set of proteins from closely related species also in FASTA. See this [pipeline](https://reslp.github.io/blog/My-MAKER-Pipeline/) and [this one](https://github.com/sujaikumar/assemblage/blob/master/README-annotation.md).
   * Output: A number of files. Run `fasta_merge` and `gff3_merge` on `master_datastore_index.log` to get a merged output. See [documentation](http://weatherby.genetics.utah.edu/MAKER/wiki/index.php/MAKER_Tutorial_for_WGS_Assembly_and_Annotation_Winter_School_2018#MAKER.27s_Output) for more info.
1. **eggNOGmapper**    ~ _1 h_    Functional annotation.
   * Input: FASTA output from Maker2. Can use a specific protein database. See documentation [here](https://github.com/jhcepas/eggnog-mapper/wiki).
   * Output: Tab-delimited columns of results.
1. **HTSeq**    ~ _8 h_    Read counting.
   * Input: SAM or BAM format alignment from Tophat. Pay attention to the --stranded option. Documentation [here](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count).
   * Output: Table with counts for all features.
1. **DESeq2**    ~ _4 h_    Differential expression analysis.
   * Input: Table from HTSeq. Use the input function `DESeqDataSetFromHTSeq`. Follow the pipeline described in the [documentation](https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf).
   * Output: Various plots.

The time sinks are **Canu** for the genome assembly, **Maker2** for annotation, **Trinity** for the RNA assembly, **Tophat** for aligning the RNA to the genome and **HTSeq**/**DESeq2** for differential expression analysis. I should prepare the settings for these analyses ahead of time so I can quickly start them outside of lab times if I have to.

I would like to have a quality assessment for an assembly done by week 16, annotate and assemble the transcriptome by week 19 and finish the differential expression analysis by week 20. This leaves one week to be flexible with. I want to give more time to the first steps since I will be unfamiliar with the data and the programs, and I will probably have time to prepare for later analyses while the earlier analyses are running which will speed things up later on.