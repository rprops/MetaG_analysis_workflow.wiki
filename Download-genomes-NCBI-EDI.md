
# Download genomes from NCBI
**From: https://www.biostars.org/p/61081/**

#### Get the list of assemblies:
```
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/genbank/bacteria/assembly_summary.txt
```
#### Parse the addresses of **complete** genomes from it:
```
awk -F '\t' '{if($12=="Complete Genome") print $20}' assembly_summary.txt > assembly_summary_complete_genomes.txt
```
#### Make a dir for data
```
mkdir GbBac
```
#### Fetch data
```
for next in $(cat assembly_summary_complete_genomes.txt); do wget -P GbBac "$next"/*genomic.fna.gz; done
```
#### Extract data
```
gunzip GbBac/*.gz
```
#### Concatenate data
```
cat GbBac/*.fna > all_complete_Gb_bac.fasta
```

# Download genomes from EDI

Required tab delimited file with first column NCBI taxon id and next ones taxonomic levels `taxid_tax.txt`.
```
awk '{FS="\t"} !/^#/ {print $1} ' taxid_tax.txt > list
awk '{FS="\t"} !/^#/ {print $6} ' assembly_summary.txt > tmp
tail -n +3 assembly_summary.txt > tmp2
paste tmp tmp2 > assembly_summary_r.txt
while read pat; do grep -w "^$pat" assembly_summary_r.txt; done < list > list2
rm assembly_summary_r.txt tmp2 tmp list
awk '{FS="\t"} !/^#/ {print $21} ' list2 | sed -r 's|(ftp://ftp.ncbi.nlm.nih.gov/genomes/all/)(GCA_.+)|\1\2/\2_genomic.fna.gz|' > genomic_file
```