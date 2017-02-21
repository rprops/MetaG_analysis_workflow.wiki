How to:  
“Measurement of bacterial replication rates in microbial communities” - Christopher T. Brown, Matthew R. Olm, Brian C. Thomas, Jillian F. Banfield

[http://dx.doi.org/10.1038/nbt.3704](http://dx.doi.org/10.1038/nbt.3704)

## 1. Map reads to bins and sort SAM files
```
mkdir iRep
bwa index ./iRep/bin2_17_idba_k52_100_s8_contig.fa
bwa index ./iRep/bin3_17_idba_k52_100_s8_contig.fa

bwa mem -t 5 ./iRep/bins/bin2_17_idba_k52_100_s8_contig.fa *_R1.fastq *_R2.fastq > ./iRep/bin2.sam
bwa mem -t 5 ./iRep/bins/bin3_17_idba_k52_100_s8_contig.fa *_R1.fastq *_R2.fastq > ./iRep/bin3.sam

samtools sort ./iRep/bin2.sam -o ./iRep/bin2.sorted.sam -@ 8 -O SAM
samtools sort ./iRep/bin3.sam -o ./iRep/bin3.sorted.sam -@ 8 -O SAM
```

## 2. 
```
```