Project Plan for Paper 2 

Project Aim:

The original research paper studies the mechanisms and characteristics that differ between the wildtype strain (R7) and mutant strains (HP126, DV3) of Streptomyces rimosus. Knowledge of these differences could lead to being able to produce more of the mutated version of the bacteria as this strain hyper-produces the important antibiotic oxytetracycline. The aim of my research is to try and replicate the article's results by attempting to compare the sequences and find the key differences leading to the mutated version being able to produce more of the antibiotic through the use of genomics, transcriptomics, differential expression and the comparison of synteny between the original strain of the bacteria (R7) and its mutated version (HP126).

The data is provided in forms of the reference genome, DNA reads and RNA reads. The reference genome file consists of three genomes: R7 which is the wildtype genome, HP126 which is the mutated genome and DV3 which is the additional mutated genome. The DNA data for the short reads is one forward and one reverse strand for each strain and then one Nanopore long read for each strain. The RNA reads are three samples for each strain (R7, HP126, DV3). The reference genomes are in the .fasta file format while the DNA and RNA reads are in .fastq.gz format. 

Analyses/Softwares:

These are the analyses that will be run during the project:
- De novo genome assembly of Nanopore reads using Flye
- Preprocessing of short reads: trimming + quality check (before and after) using Trimmomatic
- Assembly polishing with Illumina reads using Pilon
- Assembly quality assessment.
- Genome annotation using Prokka and eggNOGmapper
- Mapping and counting RNA-seq reads, and analysing differential expression using DESeq2.
- Comparisons between the hyper-producing mutant strain and the wild-type strain with transcriptomics and differential expression analysis.
- Synteny comparison between the hyper-producing mutant strain with the wild-type genome through BLASTn.

Looking at the estimated running times I'm assuming that the short reads preprocessing, the DNA assembly, the aligning process and the differential expression analysis will take the most time. A big bottleneck will also be writing and producing the scripts and code.

Time Frames/Checkpoints:

<img width="443" alt="image" src="https://github.com/user-attachments/assets/91a1bb87-0f84-4f16-8e4c-ec133833b731" />

Data Management:

The metadata obtained from databases and the article for the sequence files will be stored in an Excel file structured in a way so it can be read and understood without error by the computers. The metadata was obtained from the NCBI Sequence Read Archive and formatted to a .csv file.

The information for the project will be stored in three folders: analyses, code and data. The analyses folder will include folders for preprocessing (including trimming and quality control), genome assembly and the structural annotation. The code folder will include .sh files used for running the different steps in the project. The final data folder will include a folder for metadata (in .csv format), raw data and the trimmed data in .fastq.gz format. The final folder organisation and branches should look similar to the following format when the project is finished:

genome_analysis_project/
- analyses 
   - preprocess
      - trimming
         - …fastq.gz
      - fastqc_raw
         - report.txt 
      - fastqc_trim
         - report.txt
   - genome_assembly
      - assembly_software_settings
   - structural_annotation
      - annotation_software_settings
- code 
   - data_gathering.sh
   - preprocessing.sh
   - genome_assembly.sh
   - structural_annotation.sh
- data 
   - metadata
      - sample_info.csv
   - raw_data
      - SRR…..fastq.gz
   - trimmed_data
      - SRR…._trimmed.fastq.gz


