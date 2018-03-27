### Alignment of trimmed fastq files using bowtie2
```{shell}
bowtie2 -k 4 -X 1000 --local --mm -p 4 -x ${bowtie_index} -1 ${fq_1} -2 ${fq_2} -S ${raw_samfile}
```
