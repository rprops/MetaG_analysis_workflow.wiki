Paper can be found [here](https://academic.oup.com/bioinformatics/article/33/4/475/2623362/Recycler-an-algorithm-for-detecting-plasmids-from)  
Install (requires python-anaconda2/201607 loaded)
```
git clone https://github.com/rozovr/Recycler.git
cd Recycler
python setup.py install --user
```
Can only be used with **Megahit** or **SPAdes** assemblies
```
megahit_toolkit contig2fastg 99 k99.contigs.fa > k99.fastg

make_fasta_from_fastg.py -g k99.fastg 

bwa index k99.nodes.fasta

bwa mem ./Assembly/k99.nodes.fasta R1.fastq R2.fastq | samtools view -buS - > reads_pe.bam

samtools view -bF 0x0800 reads_pe.bam > reads_pe_primary.bam

samtools sort reads_pe_primary.bam > reads_pe_primary.sort.bam

samtools index reads_pe_primary.sort.bam

recycle.py -g k99.fastg -k 99 -b reads_pe_primary.sort.bam -i False
```