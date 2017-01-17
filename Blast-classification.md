Make sure to have Diamond installed
```
wget http://github.com/bbuchfink/diamond/releases/download/v0.8.33/diamond-linux64.tar.gz
tar xzf diamond-linux64.tar.gz
```

```
module load prodigal python-anaconda2/201607 ncbi-blast

export NR_DMD=/nfs/vdenef-lab/Shared/Ruben/databases_metaG/NR_diamond/nr.dmnd
prodigal -i ../removed_1000/final_contigs_c10K_1000_filtered.fa -a final_contigs_c10K_1000_filtered.faa -d final_contigs_c10K_1000_filtered.fna  -f gff -p meta -o final_contigs_c10K_1000_filtered.gff
cd ..

mkdir AssignTaxa
cd AssignTaxa
cp ../Annotate_gt1000/final_contigs_c10K_1000_filtered.faa .
diamond blastp -p 32 -d $NR_DMD -q final_contigs_c10K_1000_filtered.faa -a final_contigs_c10K_1000_filtered > d.out
diamond view -a final_contigs_c10K_1000_filtered.daa -o final_contigs_c10K_1000_filtered_nr.m8

```