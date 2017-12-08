# RNA-seq pipeline

## Alignment and filtering using STAR Aligner

```shell
STAR \
        --runThreadN 4 \
        --genomeDir ${genome_dir} \
        --readFilesIn ${2} ${3} \
        --readFilesCommand gunzip -c \
        --sjdbGTFfile ${GTFfile} \
        --sjdbOverhang 100
```

```shell
# Prefiltering alignments
SAMTOOLS="/tools/samtools/1.3/samtools"
 prefiltered="${prefix}.prededup.bam"
${SAMTOOLS} sort --threads 4 Aligned.out.sam | ${SAMTOOLS} view --threads 4 -F 1                                                                                                                                                             804 -f 2 -b -o ${prefiltered}

# Removing duplicates
MARKDUP="/tools/picard-tools/1.119/MarkDuplicates.jar"
dedup="${prefix}.dedup.bam"
java -Xmx4G -jar ${MARKDUP} INPUT=${prefiltered} OUTPUT=${dedup} METRICS_FILE=RE                                                                                                                                                             PORT.markdup.txt VALIDATION_STRINGENCY=LENIENT REMOVE_DUPLICATES=true


# Removing orphaned reads
preshift="${prefix}.preshift.bam"
${SAMTOOLS} view -@ 4 -F 1804 -f 2 -b ${dedup} | ${SAMTOOLS} sort -@ 4 -T preshi                                                                                                                                                             ft_sort -o ${preshift}
```


## Read summarisation

http://bioinf.wehi.edu.au/featureCounts/

```shell
featureCounts \
        -p \
        -a ${ANNOTATION} \
        -B \
        -g gene_name \
        -T 16 \
        -o feature_counts.txt \
        FM1/FM1.preshift.bam FM2/FM2.preshift.bam FM3/FM3.preshift.bam \
        KO1/KO1.preshift.bam KO2/KO2.preshift.bam KO3/KO3.preshift.bam
```

## Analysis using DESeq2

https://bioconductor.org/packages/release/bioc/html/DESeq2.html


