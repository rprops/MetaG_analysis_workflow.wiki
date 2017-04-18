Paper can be found [here](https://academic.oup.com/bioinformatics/article/33/4/475/2623362/Recycler-an-algorithm-for-detecting-plasmids-from)  
Install (requires python-anaconda2/201607 loaded)
```
git clone https://github.com/rozovr/Recycler.git
cd Recycler
python setup.py install --user
```
Can only be used with **Megahit** or **SPAdes** assemblies. E.g., `k99.contigs.fa`. This batch script will assemble your reads with `megahit`, format the output to a `recycler` compatible one, run `recycler` and annotate the ORFs with `prokka`.
Its dependencies are:
```
samtools
bwa
recycler
megahit
prokka # requires BioPerl v1.06 or higher
```

```

```

Example usage:
```
bash recycler.sh Sample-16 fastq_pairs_R1 fastq_pairs_R2
```
with `Sample-16` the sample directory which contains the `fastq` files, `fastq_pairs_R1` and `fastq_pairs_R2` are the patterns in front of `.fastq` that indicate the read `fastq` files.