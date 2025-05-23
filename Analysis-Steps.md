# Preprocess

## Initial Quality Control
The project started off with checking the raw data files to note down their names and in what format they were in. The resulting files found in /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/ included the short DNA Illumina reads and the long DNA Nanopore reads:

* SRR24413065: DNA short reads (Illumina MiSeq) of HP126
* SRR24413066: DNA long reads (Nanopore) of HP126
* SRR24413071: DNA short reads (Illumina MiSeq) of R7
* SRR24413072: DNA long reads (Nanopore) of R7

* SRR24413065_1.fastq.gz
* SRR24413065_2.fastq.gz
* SRR24413071_1.fastq.gz
* SRR24413071_2.fastq.gz

Also found in the folder were the reference genomes and the RNA short reads (not pictured). With the location of these files known it was possible to perform a quality control check using FastQC to be able to check the quality of our data before trimming it in hopes of improving them. The raw data files (Illumina reads) were controlled to check the amount of total sequences, sequence length and GC percentage as seen in table 1 and 2.

![image](https://github.com/user-attachments/assets/3daf5a8f-ac09-4179-9373-11ffb1b4e252)
![image](https://github.com/user-attachments/assets/a77aa212-080a-44e2-bc47-fab3d70a9fb9)

The FastQC code used made sure that no samples were missed:

     Samples=(SRR24413065 SRR24413071 SRR24413080)

       for Sample in "${Samples[@]}"; do
         fastqc -o "$Output" "$Input"/"${Sample}"_1.fastq.gz "$Input"/"${Sample}"_2.fastq.gz
       done

## Trimming
Using Trimmomatic the sequences were trimmed in hopes of improving the quality by removing adapters and reads with bad quality, looking at Figure 1 there is a bit of an improvement in most aspects, especially in “Per Sequence GC Content”. This proves that trimming improved the quality of the data, ensuring that the future analysis performed on the data won’t be disturbed. The trimming parameters used were: 
* LEADING:20 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:36. 

     `for Sample in "${Samples[@]}"; do`
        `trimmomatic PE \`
             `"$InputDir"/"${Sample}"_1.fastq.gz 
              "$InputDir"/"${Sample}"_2.fastq.gz \`
              `"$OutputDir"/"${Sample}"_trimmed_1_paired.fastq.gz 
               "$OutputDir"/"${Sample}"_trimmed_1_unpaired.fastq.gz \`
              `"$OutputDir"/"${Sample}"_trimmed_2_paired.fastq.gz 
               "$OutputDir"/"${Sample}"_trimmed_2_unpaired.fastq.gz \`
               `ILLUMINACLIP:$TRIMMOMATIC_ROOT/adapters/TruSeq3-PE.fa:2:30:10 \`
               `LEADING:20 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:36`
     `done`

![image](https://github.com/user-attachments/assets/e387d4b0-d80b-430f-9903-c95a385d1d1b)

_Figure 1: Per Base Sequence Quality of the Untrimmed SRR24413065_1.fastq.gz (above) versus the Trimmed SRR24413065_1.fastq.gz (below)._

# Genome assembly of Nanopore reads using Flye
Using the Nanopore long reads for the R7 wildtype strain SRR24413072.fastq.gz and the mutated strain HP126 SRR24413066.fastq.gz and the Flye module a de novo assembly could be performed using two threads. 

Example code for assembly of R7:

`flye --nano-raw "$InputDir"/SRR24413072.fastq.gz \`
    `--out-dir "$OutputDir" -t 2`

Nano and raw meant the default Flye parameters were used when performing the assemblies. With the assemblies completed statistics and quality could be analysed after running the Quast assembly evaluation program against the original R7 and HP126 genome reference fasta files.

![image](https://github.com/user-attachments/assets/ee8b1c9d-099d-4fe7-acd3-aefeb6bcd8b2)

_Figure 2: The originally assembled R7 sequence compared to its reference genome_

# Polishing with Pilon
Moving on to the polishing step the goal was to use bwa, Pilon and samtools in addition to the assemblies just made and with the Illumina reads we trimmed in the preprocessing step. The resulting polished assemblies should theoretically be an improvement of the original assemblies and can then be used in the future analysis steps. 

Following the polishing of the R7 and HP126 assemblies Quast was used again to see if the polished sequences were actually made better and with improvements in the accuracy.

Example code:

`bwa index "$ASSEMBLY"`

`bwa mem -t 2 "$ASSEMBLY" "$READ1" "$READ2" > "$WORKDIR/R7.sam"`

`samtools view -Sb "$WORKDIR/R7.sam" | samtools sort -o "$BAM"`
`samtools index "$BAM"`

`java -Xmx16G -jar $PILON_HOME/pilon.jar \`
  `--genome "$ASSEMBLY" \`
  `--frags "$BAM" \`
  `--output "R7_pilon_polished" \`
  `--tracks \`
  `--vcf \`
  `--fix all \`
  `--mindepth 10 \`
  `--changes \`
  `--outdir "$WORKDIR"`

The indexing step is done as the bwa program needs a reference genome thats already indexed to be able to perform an effective assembly. Mem aligns the paired end reads used resulting in a large .sam file that wasn't needed as the .bam file is the important file needed which is where samtools comes in transforming the file to a smaller sorted binary data file. 

* Xmx16g designates how many gigs of memory whcih is needed for big genome files 
* frags are the aligned bam files
* output just names the output file 
* tracks results in files showing coverage
* vcf is for variant results
* fix all is intended to correct things like misassemblies
* mindepth 10 specifies the minimum read depth needed for correction
* changes is for creating a file with what changes were made

![image](https://github.com/user-attachments/assets/ab19bc2e-b0a8-4357-ab59-b565f0f0addc)

_Figure 3: Polished assembly statistics for R7 compared with the original reference genome_

Looking at the statistics it can be observed that for R7 the polished assembly reduced both mismatches and indels in the sequences improving the overall accuracy. The case was the same for the HP126 assembly and polished assembly where the polished result led to less indels and mismatches.

# Annotation
With the improved polished assembly sequences the annotation step could be done using Prokka. This provides the sequence with important information to allow us to find out what function the genes provide or what process they participate in. With this information it will be much easier to see what differences there are between the two strains that enable the mutated HP126 strain to increase the production of oxytetracycline. 

Example code:

`prokka --outdir "$WORKDIR/HP126_new" --prefix HP126 --cpus 2 "$HP126_FASTA"`

`prokka --outdir "$WORKDIR/R7_new" --prefix R7 --cpus 2 "$R7_FASTA"`

The annotated files are used later when comparing the two strains but the summarised .txt output was the following:

![image](https://github.com/user-attachments/assets/4cc9facc-56b8-4db2-af79-eee31885f304)

_Figure 4: R7 annotation .txt summary_

![image](https://github.com/user-attachments/assets/f6116f58-35be-4b00-ab60-07a93c9f3eb7)

_Figure 5: HP126 annotation .txt summary_

# Comparative Genomics

For the synteny comparison between the two sequences the blast module was used with the two polished R7 and HP126 sequences as inputs. The R7 fasta sequence is made into a blast database with the HP126 sequence as the query input so the blast program can go through the two sequences and find matching regions. Blasting the two strains makes it easier to observe and compare the differences and similar regions by highligting conserved regions and differences like inversions, duplications or deletions. An e-value of 1e-10 was used to only keep the highly confident matches to try and simplify the process of looking for key differences in the ACT (Artemis Comparison Tool) program. 

Example code:

     makeblastdb -in R7_pilon_polished.fasta -dbtype nucl -out R7_db
     blastn -query HP126_pilon_polished.fasta -db R7_db \
     -out HP126_vs_R7.blast -outfmt 6 -evalue 1e-10 -num_threads 2

ACT was then used to be able to visually find the differences/similarities between R7 and HP126. The large red blocks represent conserved regions between the sequences highlighting similarity. The blue lines are instead differences the sequences matching but in reverse order signifying an inversion while black signals something missing in the sequence or annotation. The biggest blue block for inversion can be seen as the highlighted yellow block in figure 6. 

<img width="659" alt="image" src="https://github.com/user-attachments/assets/5ad13e9d-6bda-4aa5-bced-72db73d3be11" />

_Figure 6: ACT Tool output of comparing the two polished R7 and HP126 sequences with HP126_vs_R7.blast as comparison file_

This alone or combined with the other inversions and differences could be the reason leading to the upregulation/downregulation of key genes active in the production of oxytetracycline leading to the differences between the wildtype R7 strain and the more effective producer mutated strain HP126.

# Differential Expression

## RNA Mapping
When investigating the differential expression of the different genes in the sequences mapping of the RNA reads needed to be done. The results of these comparisons show us which genes are upregulated or downregulated between the two strains which will help us in finding out what genes are responsible for the difference found in the article being studied.

This was accomplished by again using bwa and samtools but now also using the RNA reads already provided. These were paired-end RNA-seq reads with forward and reverse strands for each. Using the polished fasta sequence the RNA reads could be mapped to it with the end result being three .bam files per strain that could later be used for the following read counting step.

Example code:

    for STRAIN in R7 HP126; do
        mkdir -p "$OUTDIR/$STRAIN"

    for SAMPLE in ${SAMPLES[$STRAIN]}; do
        READ1="$READDIR/${SAMPLE}_1.fastq.gz"
        READ2="$READDIR/${SAMPLE}_2.fastq.gz"
        OUTBAM="$OUTDIR/$STRAIN/${SAMPLE}_${STRAIN}_to_R7_sorted.bam"

        echo "Mapping $SAMPLE ($STRAIN) to R7 genome..."

        bwa mem -t 2 "$GENOME" "$READ1" "$READ2" | \
            samtools view -Sb - | \
            samtools sort -o "$OUTBAM"

        samtools index "$OUTBAM"
    done
    done

## Read Counting
After the mapping of RNA reads has been done featurecounts can be used to find out information about the genes and their expression and how it relates to different genomic features. For this the annotated .gff R7 file and the .bam files from the previous mapping step was needed. 

Example code:

`featureCounts -a R7.gff \`
              `-o $OUTDIR/R7_counts.txt \`
              `-t CDS \`
              `-g locus_tag \`
              `-s 0 \`
              `-T 2 -p \`
              `*.bam`

![image](https://github.com/user-attachments/assets/d8374014-9555-44b7-a569-9db2467e7726)

_Figure 7: Featurecounts output summary compared to the different replicates_

## Expression Analysis
Using RStudio and a custom script implementing DESeq2 plots could be made and some concrete results for the differences in gene expressions between the two strains could be obtained. The following were the libraries used in the RStudio code for creating the plots.

`library(DESeq2)`
`library(tidyverse)`
`library(pheatmap)`
`library(ggplot2)`
`library(RColorBrewer)`
`library(EnhancedVolcano)`

The full featurecounts read counts .txt file from the last step was read in and customised to only select Geneid, counts and converting the values to integers.

`count_data <- df %>%`

  `select(Geneid, matches("\\.bam$")) %>%`

  `rename_with(~ make.names(basename(.x)), -1) %>%`

  `column_to_rownames("Geneid")`

`count_matrix <- as.matrix(count_data)`

`stopifnot(all(apply(count_matrix, 2, is.numeric)))`

Annotations from the .gff file that was a result of the annotation step were also added to be able to see which genes are shown in the plots. 

`gff_annotations <- gff_cds %>%`

  `select(V9) %>%`

  `mutate(`

   `locus_tag = str_extract(V9, "locus_tag=([^;]+)") %>% `

   `str_remove("locus_tag="),`

  `product = str_extract(V9, "product=([^;]+)") %>% str_remove("product="),`

  `gene = str_extract(V9, "gene=([^;]+)") %>% str_remove("gene="),`

  `ec_number = str_extract(V9, "eC_number=([^;]+)") %>% str_remove("eC_number=")`

  `) %>%`

  `distinct(locus_tag, .keep_all = TRUE) `

With the data being cleaned DESeq could be run for differential expression results that could then be used for the volcano, heatmap and PCA plots.

`dds <- DESeq(dds)`

The volcano plot shown in figure 8 shows the different genes that differ in expression between the two strains. Dots to the left of 0 on the x-axis show genes that are highly expressed in the R7 strain but not in the mutated HP126 strain and vice versa for dots higher than 0 on the x-axis. Genes that appear higher on the y-axis represent higher significance than those with lower values on the y-axis. 

![Most Significant DE Genes HP126 vs R7](https://github.com/user-attachments/assets/c7519287-adf9-4246-8f15-c0c5af236a2e)

_Figure 8: Volcano plot showing the most significantly expressed genes between the two strains_

The PCA plot in figure 9 shows a clear difference in the gene expressions between the two strains. The x-axis includes 99% of the variance in the data meaning basically all of the differences between the strains is shown by looking at this axis. The plot reinforces the idea that there is a clear difference in how some of the genes are expressed between the two strains. When looking at both graphs it could be theorised that the significantly expressed genes in the volcano plot are what leads to the PCA plot result. 

![PCA Plot](https://github.com/user-attachments/assets/4eb7289d-b6fa-4952-8f5c-639d71397ac7)

_Figure 9: PCA plot capturing 99% variance on the x-axis and 0% on the y-axis_

The heatmap in figure 10 shows the top 50 genes that are differently expressed between the two strains. The rows represent the different genes with hypothetical proteins having an unknown function. The redder the shade of a specific cell the more upregulated the gene is, meaning it has a higher expression while the opposite is true if the cell is a darker shade of blue. Looking at the genes that have a known function and how upregulated or downregulated they are a conclusion can be drawn on why there is a difference in production of oxytetracycline between the two strains. 

![Heatmap](https://github.com/user-attachments/assets/a2f4ffdc-8ffa-4944-8288-adc2a3d41c42)

_Figure 10: Heatmap showing the top 50 differently expressed genes between the two strains_

# Interpretation
The article studied oxytetracylcine which is made from the different strains of  _Streptomyces rimosus_ bacteria. They wanted to gain more information on mutated strains that were better at producing oxytetracycline and found two mutated strains HP126 and DV3 and investigated the differences leading to the better results. Studying the networks and pathways led them to seeing that the better producing strains had more acetyl-CoA, maonyl Coa, better morphology, upregulations of genes and that polyketide synthase played an important role showing why the mutated strains were better producers. The mutated strains could then be used for more effective production of the antibiotic bhimamycin. 

Trying to replicate the article's findings meant using the reference genomes, improving them and then comparing and analysing the results to try and find which genes were responsible for these key differences and if they were upregulated or downregulated in the mutated HP126. The final results of the synteny comparison combined with the differential expressions can be analysed to try and identify these key genes and structural variations leading to their changed expression. 

Looking at the synteny comparison there are quite a few regions not conserved between the sequences indicating differences and inversions, especially the large highlighted yellow block in figure 6, that most likely lead to the difference in gene expression.

The volcano plot produced as a result of the differential expression analysis shows that there is a clear sign of a difference in genes that are upregulated or downregulated. Some of these genes include polyketide synthase and 3-ketoacyl-CoA thiolases which is invloved in the metabolism of CoA that improved the production of oxytetracyline as mentioned in the article. The PCA plot represents the separation in terms of principal components showing the significant difference in the gene expression levels between the R7 wildtype strain and the mutated HP126 strain. The heatmap also effectively highlights the genes which are upregulated or downregulated when comparing the strains. 

This replicates the article's findings where the genomic rearrangements and differences in differential gene expression in the pathways responsible for
polyketide and CoA metabolism are the reasons for the HP126 strain being a more efficient producer of oxytetracycline contributing to its more effective production of the antibiotic. 

# Future Improvements
If the project were to be done again I would've opted for also comparing the R7 and HP126 sequences with the mutated DV3 sequence to try and find more differences or to see if the same differences can be found between R7/HP126 as with R7/DV3 and even HP126/DV3. I would've also liked to improve the featurecounts output that had a quite large percentage of Unassigned_NoFeatures. I think a lot of the code could've been improved upon as well as the parameters used in some of the steps. Doing that would've probably resulted in cleaner assemblies and have made it easier to find the key differences as with the current results some of them could be skewed because of artefacts or mistakes made in previous steps.