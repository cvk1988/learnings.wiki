# 10-8-2020
 * Transfer files from PC to HPC example:
    * $scp filename.zip corykeith@sftp.hpc.arizona.edu:/path/to/corykeith/directory
 * Mock community order of operations.
    1. Make haplotypes using random mutations along the genome from a given percent command
    2. Generate percent abundance in a total population adding to 100%
    3. Makes a simulated illumina dataset using GEMSim
 * GEMSim explanation: https://bmcgenomics.biomedcentral.com/articles/10.1186/1471-2164-13-74

# 10-12-20
 * Transferred artificial mock communities from Basecamp to HPC
 * Wrote script for testing dataset 1mut_5haplo_100k with savage
 * submitted script to HPC for running 
 * wrote script to build bowtie2 index
 * ran bowtie2-index script
 * wrote trinity script for mock community
 * ran trinity script on 1mut_5haplo_100k
 * began analysis of trinity results:
    * 11 contigs built from reads that were generated 5 haplotypes
    * reference based assembly to haplotype sequences found in genious folder: Local/CaptureSeq/Trinity_mock_1mut_10.12.20 
    * runtime was 34:04

# 10.13.20
 * Indexed gossypium raimondii and gossypium_hirsutum for bowtie alignment
 * Indexed CLCuMV WA01 and CLCuMB WA01 for bowtie alignment
 * SAM alignment of 1mut_5haplo_100k reads to CLCuMV index
    * -q flag before each read file if fastq
 * SAVAGE ran into a walltime for the submitted job before results
    * need to check with Alise, perhaps my order of operations is incorrect
 * CLiqueSNV with above SAM file


 
