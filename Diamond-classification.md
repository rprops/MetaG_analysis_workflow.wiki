Source: https://github.com/chrisquince/DESMAN#taxa_assignment  

**Important** Make sure you have already formatted your contig fasta headers to a compatible version by using this script from Anvi'o:
```
anvi-script-reformat-fasta contigs_1000_filtered.fa -o contigs_1000_filtered-fixed.fa -l 0 --simplify-names
```

This is a gene based approach.  
Make sure to have Diamond installed (20,000x faster than regular blast). For the binary version:  
```
wget http://github.com/bbuchfink/diamond/releases/download/v0.8.33/diamond-linux64.tar.gz
tar xzf diamond-linux64.tar.gz
```
Also download the NR database from NCBI and format it for diamond
```
wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nr.gz
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/prot.accession2taxid.gz
diamond makedb --in nr.gz -d nr --threads 40
```
Next make a taxlist to link to taxonomy.  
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
sed -i "s/tax_id/0/g" lineages_filtered.tsv
sed -i "s/superkingdom/_0/g" lineages_filtered.tsv
sed -i "s/phylum/_1/g" lineages_filtered.tsv
sed -i "s/class/_2/g" lineages_filtered.tsv
sed -i "s/order/_3/g" lineages_filtered.tsv
sed -i "s/family/_4/g" lineages_filtered.tsv
sed -i "s/genus/_5/g" lineages_filtered.tsv
sed -i "s/species/_6/g" lineages_filtered.tsv
``` 
This file doesn't quite work yet so for now use this one:
```
wget https://desmandatabases.s3.climb.ac.uk/all_taxa_lineage_notnone.tsv
```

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

python ~/DESMAN/scripts/Lengths.py -i final_contigs_gt1000_c10K.faa > final_contigs_gt1000_c10K.len
python ~/DESMAN/scripts/ClassifyContigNR.py final_contigs_gt1000_c10K_nr.m8 final_contigs_gt1000_c10K.len -o final_contigs_gt1000_c10K_nr -l /nfs/vdenef-lab/Shared/Ruben/databases_metaG/NR_diamond/all_taxa_lineage_notnone.tsv -a /nfs/vdenef-lab/Shared/Ruben/databases_metaG/NR_diamond/prot.accession2taxid

# Specify level of classification here (e.g. 4 = order level)
~/DESMAN/scripts/Filter.pl 4 < final_contigs_gt1000_c10K_nr_contigs.csv > classification_contigs_order.csv
~/DESMAN/scripts/Filter.pl 5 < final_contigs_gt1000_c10K_nr_contigs.csv > classification_contigs_family.csv
```

# Format for vizbin
```
cat classification_contigs_order.csv | sed 's/,/\t/g' > classification_contigs_order.tsv
cat classification_contigs_family.csv | sed 's/,/\t/g' > classification_contigs_family.tsv
```

Then run the following RScript on the chosen output file. This will output an annotation file :<code>Annotation_vizbin.csv</code>.
```
diamond2vizbin.R classification_contigs_family.tsv contig_ids-filtered.txt
```

The contig ID file is generated as such:
```
grep ">" contigs_1000_filtered-fixed.fa | sed "s/>//g" > contig_ids-fixed.txt
```

In case Vizbin gives an error when using the vizbin annotation file, open it in excel and retype the label column name, resave and try again. This should fix the issue.