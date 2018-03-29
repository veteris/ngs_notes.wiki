working dir: CHIP/

### Alignment of trimmed fastq files using bowtie2

Run 27-03-2018
```{shell}
bowtie2 -k 4 -X 1000 --local --mm -p 4 -x ${bowtie_index} -1 ${fq_1} -2 ${fq_2} -S abcam.bw2.sam
```

Run 28-03-2018
### Convert SAM file to BAM file and get flag statistics
```{shell}
samtools view -u abcam.bw2.sam | samtools sort -@ 4 -o abcam.raw.bam
samtools flagstat abcam.raw.bam > flagstat.raw.txt
```
Flagstat.raw.txt
```{shell}
177490084 + 0 in total (QC-passed reads + QC-failed reads)
72380738 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
132613747 + 0 mapped (74.72% : N/A)
105109346 + 0 paired in sequencing
52554673 + 0 read1
52554673 + 0 read2
20774458 + 0 properly paired (19.76% : N/A)
34230984 + 0 with itself and mate mapped
26002025 + 0 singletons (24.74% : N/A)
12522262 + 0 with mate mapped to a different chr
4688334 + 0 with mate mapped to a different chr (mapQ>=5)
```

```{shell}
samtools view -F 1540 -u abcam.raw.bam | samtools sort -n -@ 4 -o abcam.namesrt.bam
```

Run 29-03-2018
```{shell}
samtools fixmate -r abcam.namesrt.bam abcam.fixmate.bam
samtools view -@ 4 -u abcam.fixmate.bam | samtools sort -@4 -o abcam.filt.bam
MARKDUP="/tools/picard-tools/1.119/MarkDuplicates.jar"
java -Xmx8G -jar ${MARKDUP} INPUT=abcam.filt.bam output=abcam.dup.bam METRICS_FILE=abcam.markdup.txt VALIDATION_STRINGENCY=LENIENT REMOVE_DUPLICATES=false
samtools view -@ 4 -F 1540 -u -b abcam.dup.bam | samtools sort -@ 4 -o abcam.final.bam
samtools index abcam.final.bam
samtools flagstat abcam.final.bam > flagstat.final.txt
```

### Peak calling
```{shell}
macs2 callpeak -t abcam.final.bam -c input.final.bam -f BAMPE -g mm -n abcam_chip -B -q 0.1 --keep-dup all --SPMR
annotatePeaks.pl ${PEAKFILE} mm10 -gtf ${GENCODE_GTF}
```