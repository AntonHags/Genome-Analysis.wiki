# Preprocess

## Initial Quality Control
The project started off with checking the raw data files to note down their names and in what format they were in. The resulting files included both the short DNA Illumina reads and the long DNA Nanopore reads:

* SRR24413065: DNA short reads (Illumina MiSeq) of HP126
* SRR24413066: DNA long reads (Nanopore) of HP126
* SRR24413071: DNA short reads (Illumina MiSeq) of R7
* SRR24413072: DNA long reads (Nanopore) of R7

* SRR24413065_1.fastq.gz
* SRR24413065_2.fastq.gz
* SRR24413071_1.fastq.gz
* SRR24413071_2.fastq.gz

With the location of these files written down it’s now possible to perform a quality control check using FastQC to be able to check the quality of our data before we trim it in hopes of improving them. The raw data files (Illumina reads) were controlled to check the amount of total sequences, sequence length and GC percentage as seen in table 1 and 2.

![image](https://github.com/user-attachments/assets/3daf5a8f-ac09-4179-9373-11ffb1b4e252)
![image](https://github.com/user-attachments/assets/a77aa212-080a-44e2-bc47-fab3d70a9fb9)

## Trimming
Using Trimmomatic the sequences were trimmed in hopes of improving the quality by removing adapters and reads with bad quality, looking at Figure 1 there is a bit of an improvement in most aspects, especially in “Per Sequence GC Content”. This proves that trimming improved the quality of the data, ensuring that the future analysis performed on the data won’t be disturbed. The trimming parameters used were: 
* LEADING:20 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:36.

The FastQC code used made sure that no samples were missed:

Samples=(SRR24413065 SRR24413071 SRR24413080)

for Sample in "${Samples[@]}"; do
    fastqc -o "$Output" "$Input"/"${Sample}"_1.fastq.gz "$Input"/"${Sample}"_2.fastq.gz
done

![image](https://github.com/user-attachments/assets/e387d4b0-d80b-430f-9903-c95a385d1d1b)

_Figure 1: Per Base Sequence Quality of the Untrimmed SRR24413065_1.fastq.gz (above) versus the Trimmed SRR24413065_1.fastq.gz (below)._

Looking at Figure 1 showing the Per Base Sequence Quality between the untrimmed and trimmed sequences there is a clear improvement.

# Genome assembly of Nanopore reads using Flye
Using the Nanopore long reads for the R7 wildtype strain SRR24413072.fastq.gz and the mutated strain HP126 SRR24413066.fastq.gz and the Flye module a de novo assembly could be performed. 

Example code for assembly of R7:

flye --nano-raw "$InputDir"/SRR24413072.fastq.gz \
    --out-dir "$OutputDir" -t 2

Nano and raw meant the default Flye parameters were used when performing the assemblies. With the assemblies completed statistics and quality could be analysed after running the Quast assembly evaluation program against the original R7 and HP126 genome reference fasta files.

![image](https://github.com/user-attachments/assets/ee8b1c9d-099d-4fe7-acd3-aefeb6bcd8b2)

_Figure 2: The originally assembled R7 sequence compared to its reference genome_

# Polishing with Pilon
Moving on to the polishing step the goal was to use bwa, Pilon and samtools in addition to the assemblies just made and with the Illumina reads we trimmed in the preprocessing step. The resulting polished assemblies should theoretically be an improvement of the original assemblies and can then be used in the future analysis steps. 

Following the polishing of the R7 and HP126 assemblies Quast was used again to see if the polished sequences were actually made better and with improvements in the accuracy.

Example code:

bwa index "$ASSEMBLY"

bwa mem -t 2 "$ASSEMBLY" "$READ1" "$READ2" > "$WORKDIR/R7.sam"

samtools view -Sb "$WORKDIR/R7.sam" | samtools sort -o "$BAM"
samtools index "$BAM"

java -Xmx16G -jar $PILON_HOME/pilon.jar \
  --genome "$ASSEMBLY" \
  --frags "$BAM" \
  --output "R7_pilon_polished" \
  --tracks \
  --vcf \
  --fix all \
  --mindepth 10 \
  --changes \
  --outdir "$WORKDIR"

![image](https://github.com/user-attachments/assets/ab19bc2e-b0a8-4357-ab59-b565f0f0addc)

_Figure 3: Polished assembly statistics for R7 compared with the original reference genome_

Looking at the statistics it can be observed that for R7 the polished assembly reduced both mismatches and indels in the sequences improving the overall accuracy. The case was the same for the HP126 assembly and polished assembly where the polished result led to less indels and mismatches.

# Annotation
With the improved polished assembly sequences the annotation step could be done using Prokka. This provides the sequence with important information to allow us to find out what function the genes provide or what process they participate in. With this information it will be much easier to see what differences there are between the two strains that enable the mutated HP126 strain to increase the production of oxytetracycline. 

Example code:

prokka --outdir "$WORKDIR/HP126_new" --prefix HP126 --cpus 2 "$HP126_FASTA"

prokka --outdir "$WORKDIR/R7_new" --prefix R7 --cpus 2 "$R7_FASTA"

The annotated files are used later when comparing the two strains but the summarised .txt output was the following:

![image](https://github.com/user-attachments/assets/4cc9facc-56b8-4db2-af79-eee31885f304)

_Figure 4: R7 annotation .txt summary_

![image](https://github.com/user-attachments/assets/f6116f58-35be-4b00-ab60-07a93c9f3eb7)

_Figure 5: HP126 annotation .txt summary_

# Comparative Genomics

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

featureCounts -a R7.gff \
              -o $OUTDIR/R7_counts.txt \
              -t CDS \
              -g locus_tag \
              -s 0 \
              -T 2 -p \
              *.bam

![image](https://github.com/user-attachments/assets/d8374014-9555-44b7-a569-9db2467e7726)

_Figure 6: Featurecounts output summary compared to the different replicates_

## Expression Analysis
Using RStudio and a custom script implementing DESeq2 plots could be made and some concrete results for the differences in gene expressions between the two strains could be obtained. 

The volcano plot shown in figure 7 shows the different genes that differ in expression between the two strains. Dots to the left of 0 on the x-axis show genes that are highly expressed in the R7 strain but not in the mutated HP126 strain and vice versa for dots higher than 0 on the x-axis. Genes that appear higher on the y-axis represent higher significance than those with lower values on the y-axis. 

![Most Significant DE Genes HP126 vs R7](https://github.com/user-attachments/assets/c7519287-adf9-4246-8f15-c0c5af236a2e)

_Figure 7: Volcano plot showing the most significantly expressed genes between the two strains_

The PCA plot in figure 8 shows a clear difference in the gene expressions between the two strains. The x-axis includes 99% of the variance in the data meaning basically all of the differences between the strains is shown by looking at this axis. The plot reinforces the idea that there is a clear difference in how some of the genes are expressed between the two strains. When looking at both graphs it could be theorised that the significantly expressed genes in the volcano plot are what leads to the PCA plot result. 

![PCA Plot](https://github.com/user-attachments/assets/4eb7289d-b6fa-4952-8f5c-639d71397ac7)

_Figure 8: PCA plot capturing 99% variance on the x-axis and 0% on the y-axis_

The heatmap in figure 9 shows the top 50 genes that are differently expressed between the two strains. The rows represent the different genes with hypothetical proteins having an unknown function. The redder the shade of a specific cell the more upregulated the gene is, meaning it has a higher expression while the opposite is true if the cell is a darker shade of blue. Looking at the genes that have a known function and how upregulated or downregulated they are a conclusion can be drawn on why there is a difference in production of oxytetracycline between the two strains. 

![Heatmap](https://github.com/user-attachments/assets/a2f4ffdc-8ffa-4944-8288-adc2a3d41c42)

_Figure 9: Heatmap showing the top 50 differently expressed genes between the two strains_

# Interpretation
In the article their results show that the mutated HP126 strain had larger amounts of acetyl-CoA and malonyl Coa and increased oxytetracycline production. They also mention that oxytetracylcine synthesis is linked to polyketide synthase.

The volcano plot produced as a result of the differential expression analysis shows that there is a clear sign of a difference in genes that are upregulated or downregulated. Some of these genes include polyketide synthase and 3-ketoacyl-CoA thiolases which is invloved in the metabolism of CoA. This replicates the article's findings where these are some of the reasons for the HP126 strain being a more efficient producer of oxytetracycline. 

The PCA and heatmap plots further shows the clear differences in some of the gene's expression levels between the R7 wildtype strain and the mutated HP126 strain increasing the support for the article's results being correct. 

