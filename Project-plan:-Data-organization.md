# The data
I will use the data subset in folder `scaffold06`. This contains trimmed PacBio and Illumina DNA reads, as well as trimmed and untrimmed Illumina RNA reads.

## WGS data
`SRR6037732` contains PacBio reads, from a Musang King durian fruit stalk. The reads are paired.

`SRR6058604` contains Illumina reads from the same sample. These reads are also paired.

File names containing 1P are paired forward reads, 1U unpaired forward reads, 2P paired reverse reads and 2U unpaired reverse reads. They are output from Trimmomatic.

# Organization
The sequence input/output of different analyses will go in `durian-analysis/analyses`, in folders sorted by date.

The scripts and configuration files for the programs will go in `durian-analysis/code`.

The original data will go in `durian-analysis/data`.