### Tools used

| Program | Language | Website | Documentation | Notes|
|---|---|---|---|---|
| Deeptools | Python | https://github.com/deeptools/deepTools | https://deeptools.readthedocs.io/en/latest/index.html | |

### Adapter trimming

**Using cutadapt**

**Using Trimmomatic**


### Alignment

Which one to use:
1) bwa aln for ~50bp reads
2) bwa mem for >70bp reads
3) bowtie2 gives more fine control of alignment
4) STAR is faster but the documentation is a mess to figure out

**Using STAR aligner**

**Using bwa aln**
```shell
bwa aln \
  -q 5
  -l 32 \
  -k 2 \
  -t 8 \
  ${bwa_index}  $fastq_file_1 > $sai_file_1

bwa sampe \
  -a 1000 \
  $index
  $sai1
  $sai2
  fq1
  fq2
| gzip -nc > abcam.bwa.sam
```
**Using bwa mem (longer reads)**

```{shell}
bwa mem \
  -t ${THREAD_NO} \
  -M \
  mm10.fa pair_1.fq pair2.fq > chip.sam
  
```


**Using bowtie2**
```shell
bowtie2 \
  -k 4 \ # report at most 4 alignments
  -X 300 \ # Maximum fragment length for paired-end alignment
  --local \
  --mm \ # Memory mapped
  -p 4 \ # Threads
  -x ${bowtie_index} \ 
  --no-mixed \
  --no-discordant \ 
  --dovetail \
  -1 ${FASTQ_1} -2 ${FASTQ_2} \
  -S ${RAW_SAM_FILE}
```
### Filtering

samtools documentation: <http://www.htslib.org/doc/samtools.html>

Explanation of the samtools flags: <https://broadinstitute.github.io/picard/explain-flags.html>

-F 1548 -f 2 : keeps the multimapping reads

-F 1804 -f 2 : removes the multimapping reads

```shell
samtools -u ${RAW_SAM_FILE} | samtools sort -@ 4 -o ${RAW_BAM_FILE}
samtools view -F 1548 -f 2 -q 30 -u ${RAW_BAM_FILE} | samtools sort -n -@ 4 -o {$NAMESRT_BAM} 
samtools fixmate -r ${NAMESRT_BAM} ${FIXMATE_BAM}
samtools view -F 1548 -f 2 -u ${ALIGNED}.fixmate.SAM | samtools sort -@ 4 -o {$ALIGNED}.filt.SAM
```

### Deduplication

```shell
java -Xmx4G -jar ${MARKDUP} INPUT=${ALIGNED}.filt.SAM OUTPUT=${ALIGNED}.dedup.SAM METRICS_FILE=${ALIGNED}.dedup.QC VALIDATION_STRINGENCY=LENIENT ASSUME_SORTED=TRUE REMOVE_DUPLICATES=FALSE
```

