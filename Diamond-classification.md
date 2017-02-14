Source: https://github.com/chrisquince/DESMAN#taxa_assignment  

This is a gene based approach.  
Make sure to have Diamond installed (20,000x faster than regular blast). For the binary version:  
```
wget http://github.com/bbuchfink/diamond/releases/download/v0.8.33/diamond-linux64.tar.gz
tar xzf diamond-linux64.tar.gz
```
Also download the NR database from NCBI and format it for diamond
```
wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nr.gz
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/gi_taxid_prot.dmp.gz
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/prot.accession2taxid.gz
diamond makedb --in nr.gz -d nr --threads 40
```
Next make a taxlist to link to taxonomy
Clone [this](https://github.com/zyxue/ncbitax2lin) repository.
Make sure to have <code>python-anaconda2/201607</code> loaded. 
```
cd ncbitax2lin
make
```
Then unzip the file and format it to tsv 
```
gunzip lineages.csv.gz
cat lineages.csv | sed 's/,/\t/g' > lineages.tsv
cut -f1,2,3,4,5,6,7,8 lineages.tsv > lineages_filtered.tsv
```

# Python way

http://etetoolkit.org/download/








Optional, is to use `-sensitive` or `--more-sensitive` flag on diamond command, which is better for aligning longer sequences.
```
module load prodigal python-anaconda2/201607 ncbi-blast R

export NR_DMD=/nfs/vdenef-lab/Shared/Ruben/databases_metaG/NR_diamond/nr.dmnd
prodigal -i ../removed_1000/final_contigs_c10K_1000_filtered.fa -a final_contigs_c10K_1000_filtered.faa -d final_contigs_c10K_1000_filtered.fna  -f gff -p meta -o final_contigs_c10K_1000_filtered.gff
cd ..

mkdir AssignTaxa
cd AssignTaxa
cp ../Annotate_gt1000/final_contigs_c10K_1000_filtered.faa .
diamond blastp -p 40 -d $NR_DMD -q final_contigs_c10K_1000_filtered.faa -a final_contigs_c10K_1000_filtered > d.out
diamond view -a final_contigs_c10K_1000_filtered.daa -o final_contigs_c10K_1000_filtered_nr.m8

DEF_DMP_FILE = "/nfs/vdenef-lab/Shared/Ruben/databases_metaG/NR_diamond/gi_taxid_prot.dmp"
DEF_LINE_FILE = "/nfs/vdenef-lab/Shared/Ruben/databases_metaG/NR_diamond/all_taxa_lineage_notnone.tsv"

python $DESMAN/scripts/Lengths.py -i final_contigs_gt1000_c10K.faa > final_contigs_gt1000_c10K.len
python $DESMAN/scripts/ClassifyContigNR.py final_contigs_gt1000_c10K_nr.m8 final_contigs_gt1000_c10K.len -o final_contigs_gt1000_c10K_nr -l /mypath/all_taxa_lineage_notnone.tsv -g /mypath/gi_taxid_prot.dmp

Filter.pl 8 < final_contigs_gt1000_c10K_nr_contigs.csv | grep -v "_6" | grep -v "None" > final_contigs_gt1000_c10K_nr_species.csv

Validate.pl --cfile=../Concoct/clustering_gt1000.csv --sfile=final_contigs_gt1000_c10K_nr_species.csv --ffile=../contigs/final_contigs_c10K.fa --ofile=Taxa_Conf.csv

ConfPlot.R -c Taxa_Conf.csv -o Taxa_Conf.pdf 
```