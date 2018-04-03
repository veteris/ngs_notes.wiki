### ChIP analysis using bowtie2 and MACS2

Reads were aligned to mm10 genome using bowtie2 (version 2.2.6) and the following parameters: -X 1000 --local

Aligned reads were filtered with samtools (version 1.7) using the following parameters: -F 1804 -f 2 -q 30

Peaks were called using MACS2 (version 2.1.1) with a q-value (FDR) threshold of 10%: -q 0.1