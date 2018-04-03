### ATAC-seq analysis pipeline

Based on the ENCODE 3 pipeline: https://docs.google.com/document/d/1f0Cm4vRyDQDu0bMehHD7P7KOMxTOP-HiNoIvL1VcBt8/edit#heading=h.9ecc41kilcvq

```{shell}
bowtie2 -k 4 -X 2000 --local --mm --threads 4 -x ${BOWTIE_IDX} -1 {FQ_1} -2 {FQ_2} -S ${IDX}.raw.sam
samtools view -u ${IDX}.raw.sam | samtools sort -@ 4 -o ${IDX}.raw.bam
samtools view -F 524 -f 2 -u ${IDX}.raw.bam | samtools sort -@ 4 -n -o ${IDX}.namesrt.bam

samtools view -h ${IDX}.namesrt.bam | assign_multimappers.py -k 4 --paired-end > ${IDX}.mmap.bam
samtools fixmate -r ${IDX}.mmap.bam ${IDX}.fixmate.bam
samtools view -F 1804 -f 2 -u ${IDX}.fixmate.bam | samtools sort -@ 4 -o ${IDX}.filt.bam

java -Xmx8G -jar ${MARKDUP} INPUT=${IDX}.filt.bam output=${IDX}.dup.bam METRICS_FILE=${IDX}.markdup.txt VALIDATION_STRINGENCY=LENIENT REMOVE_DUPLICATES=false

```