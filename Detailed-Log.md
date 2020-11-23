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

# 10.14.20
 * CliqueSNV data analysis in Geneious path: Local/Cotton Project/ CliqueSNV_mock_1mut
    * 3 assembled haplotypes of frequencies 33%, 14% and 7.2%
    * 33% haplotype had 4 SNPS from the mock community haplotype 1
    * the other two haplotypes were chimera sequences
 * Haphpipe installation problems
    * GATK registration problem
        * installed GATK by downloading tar from: https://software.broadinstitute.org/gatk/download/archive (v3.8)
        * also installed GATK by bioconda: conda install -c conda-forge -c bioconda gatk
        * fixed issue by renaming GATK.tar file in /home/u32/corykeith/tools to GenomeAnalysisTK[-3.8.tar.bz2
    * I started over from scratch, removing all previous work, from the installation documentation
: https://gwcbi.github.io/haphpipe_docs/install/#predicthaplo-installation-instructions
    * problems solving the environment. I will ask for help from Alise on Thursday.
        * I left it running and the environment was solved. I don't know what this means, so I will ask Alise.
        * Installation moved forward:
            * warning: "Executing transaction: /  
For Linux 64, Open MPI is built with CUDA awareness but this support is disabled by default.
To enable it, please set the environmental variable OMPI_MCA_opal_cuda_support=true before
launching your MPI processes. Equivalently, you can set the MCA parameter in the command line:
mpiexec --mca opal_cuda_support 1 ..."
    *Problems solved, demo dataset work. Next steps are to learn the documentation

 * Registered for a workshop on Nov 6 and 7

# 10/15/20
 * Meeting with Alise
    * changed the --split usage in the savage_mock.sh to 8 because the coverage was too high and may have been an issue with the wall time
        *this is called threading: processes working in parallel with a partitioned dataset
    * changed the walltime to 72:00:00 just in case
    * CLiqueSNV problems with assembling haplotypes were discussed
        * perhaps not enough variation in the sample as mutations
        * problems with the frequency were discussed. Raising an issue on Github, perhaps it is a problem with our mock_dataset
 * Haphpipe work
    * reference based assembly worked on the 1mut dataset 
    * denovo assembly requires a .gtf file. I was unsure of this file type
        * it is a Gene transfer file which has detailed information on annotations of a genome.
        * they can be downloaded from genbank as a .gff file which can be converted to a .gtf file: https://bioinformatics.stackexchange.com/questions/11042/how-to-convert-gff-to-gtf
        * Installed PredictHaplo_reference and PredictHaplo denovo: https://bmda.dmi.unibas.ch/software.html
            * had to run $make to compile the program
            * need to make a config file to run the program
        * PredictHaplo requires an interval.txt file. I am not sure what this is, but I can find out
 * SAVAGE work
    * the changes to the PBS script on the mock community worked for the first stage. The problem was with the threads.
    * Stage a was the only completed stage out of three, the issue was raised on git and I can look for solutions to my problems when I have more time, as it was answered
 * Metrics of comparisons of tools: https://www.sciencedirect.com/science/article/pii/S1567134820301088?via%3Dihub
    * section 2.3 describes Recall and Precision
        * Recall: Ability to recall the correct haplotypes
        * Precision: not calling false negatives 
# 10/20/2020
 * Read the issue resolution on CliqueSNV
    * he suggested the -tf parameter is set too high at 5% even though the frequency of the least abundant haplotype is set to 6.25%. I will attempt to address this before I flag the issue
 * Updated Conda
 * .gff to .gtf file conversion
    * AGAT seems to be the best from reading blogs: https://github.com/NBISweden/AGAT
    * installed AGAT in an environment on the HPC
 * I downloaded the .gff3 file from GenBank
    * CLCuMV NCBI Reference Sequence: NC_011804.1
    * Send To > Complete Record > File > GFF3
    * converted to gtf with AGAT
        * wrote script for AGAT in scripts folder
 * still need an interval_txt file for predicthaplo as part of the haphpipe pipeline
    * define subsets of the genome in interval notation
    * Interval formats found from GATK documentation: https://gatk.broadinstitute.org/hc/en-us/articles/360035531852-Intervals-and-interval-lists
        * Picard style
        * BED format
        * VCF file
        * GATK style
        * haphpipe documentation does not specify the type of file for the interval list, but says .txt so maybe Picard?
# 10/22/20
 * CliqueSNV troubleshoot
    * lowered -tf value to 0.01 to attempt to assemble all haplotypes at correct frequencies
 * code block:
 
```bash
the three ` signal code block followed immediately by the name of the language, then a new line, new line, and finally three boop boop boops
```
 * predicthaplo troubleshoot:
     * looked at usage and the argument flag in the haphpipe documentation was wrong for the intervals
     * needed to add predicthaplo path to the haphpipe_predicthaplo.sh using:
```bash
export PATH=$PATH:/path/to/fuckingtool
```

# 11/7/20 (Workshop)
 * Best practices for data structure and reporducibility
 * cookiecutter
 * git
 * directory structure!!!
 * Biden projected president elect, so lots of tequila

# 11/8/20 (Workshop)
 * R workshop on cloud
 * tidyverse
 * ggplot
 

# 11/10/20
 * wrote scripts to unzip all files from plate 2
 * set up directory structure for captureseq project on xdisk/jkbrown
 * set up aliases on .bashrc for ease of travel between my home directory and xdisk
 * need to work on best practices for directory structure
 * built indexes for gossypium and clcu
 * need to learn how to use multiple indexes to align reads in one run? is this possible?
 * installed trimmomatic
     * need to learn usage and write a script: http://www.usadellab.org/cms/?page=trimmomatic
     * find info for the illumina adapters
     * need to look in cotton report for information on illumina machine
 * I need to find out where the unused files will be stored when aligning the reads to cotton so I can pipe those reads to the next bowtie alignment to the CLCuMuV and B reads
 * Moved Captureseq data to EMPRESS

# 11/11/20
 * Trimmomatic usage script
    * Trueseq3-PE primers
 * bowtie2 alignment with WA05 as a test
    * the SAM file was generated with a few reads aligning, but I don't know where the unused reads are!
    * found the unused reads needed the --un-conc argument with the path to where to put the reads
 * can use unaligned reads to assembled genomes in pipe
    * WA05 alignment was CLCuMuV
    * ran in to problems with the 5' and 3' terminal ends not aligning, but found a solution I used earlier by pasting some sequences on each end to simulate a circle. found that it is "common" here: https://www.biostars.org/p/341684/
 * ran cliquesnv on WA05 SAM file. 
    * 25 haplotypes with minor to no changes in the whole genome. this is turning into a crap shoot
 * started assembly of WD08 because it has the highest number of reads for Mac07 variety

# 11/12/20
 * Added 160nt to either both ends of the linear helper and beta to simulate a circle and rebuilt the bowtie2 indices for reference based alignment
 * made the new indexes using the circular simulated references of CLCuMuB and CLCuMuV
 * wrote for loop iterative scripts to handle multiple files for trimmomatic to be used with all of the capseq data
    * wrote scripts in bowtie2 to align reads to cotton, take the unused reads and align to CLCuMuV, and then take the unused reads to align to CLCuMuB. There are 3 bowtie scripts and 1 trimmomatic script
 * showed alise my scripts and she suggested to move away from hardcoding my directory structure. I made the directory structure in the shell and then assigned variables to the location of the directory and then called them in the arguments of the scripts. 
    * she told me to make a config.sh file to assign all of the variables and to make the directory structure so that when I run a run.sh script anywhere it will make the directory structure I want, name the files how I want, and use the files in a parallel pipeline.
     * still don't full understand this, but I am going to try to find out what she means by reading her code from: https://github.com/aponsero/Haplo_mock_generator. Also, will definitely look in her other repos to see if I can familiarize myself with the tools.
 * should I move forward with assembling all of the consensus genomes using a reference based assembler? I think I need to learn best practices before I jump in, just in case I never learn and move on because I have results.
 * WD08 had less than 100 reads which assembled to helper or sat. Mac07 seems to have little promise in sifting out viral genomes. DERN!

# 11/16/20

* Need to revist the config file and the pipeline strategy. Using iterative for loops with hardcoded paths is apparently not good practice and it will cause problems in parallelization for larger datasets. 
* I need to start pushing my projects and scripts to get so Alise can make corrections and suggestions. Also as a part of best practices.

# 11/23/20

* Built Bowtie2 indices for cacao genomes. Stored in: /xdisk/jkbrown/mig2020/rsgrps/jkbrown/cory/reference_genomes/bowtie2_indices.
* started aligning USDA reads in an iterative for loop to the individual bowtie indices (6 in total). I wonder if I can add all files to one database with > as a delimiter in fasta files? Need to follow up.
* aligned all reads to the 6 indices in subsequent steps.
* de novo assembled using SPades default parameters.


