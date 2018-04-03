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
sambamba markdup -t 4 --tmpdir=/processing/PROCESSING/Embryology/tools/ ${IDX}.filt.bam ${IDX}.dup.bam

samtools view -F 1804 -f 2 -b ${IDX}.dup.bam | samtools sort -@ 4 -n -T preshift_sort -o ${IDX}.final.bam
bedtools bamtobed -i ${IDX}.final.bam -bedpe | awk -v OFS="\t| '{if($9=="+"){print $1,$2+4,$6+4}else if($9=="-"){print $1, $2-5,$6-5}}' > ${IDX}.final.bed
sambamba index ${IDX}.final.bam

macs2 callpeak -t ${IDX}.final.bed -f BED -n ${IDX} -g mm -p 0.01 --no-model --shift 100 --extsize 200 -B --SPMR --broad --keep-dup all --call-summits

```