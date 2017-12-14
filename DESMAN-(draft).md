# Format files
We apply the DESMAN pipeline to a single Metagenome Assembled Genome (MAG) of interest. We also start from the IMG formatted fasta file.  

```
# Start by removing everything after first space in header of fasta file.
awk '{print $1}' MAG8.SU-M110-DCMD.fa > MAG8.SU-M110-DCMD-simplified.fa

# prodigal/2.6.3
prodigal -i MAG8.SU-M110-DCMD-simplified.fa -a MAG8.SU-M110-DCMD.faa -d MAG8.SU-M110-DCMD.genes.fa  -f gff -p single -o MAG8.SU-M110-DCMD.gff > p.out

# Have ncbi-blast and parallel loaded
export COGSDB_DIR=/scratch/vdenef_fluxm/rprops/DESMAN/DESMAN_MAG8/rpsblast_cog_db
/home/rprops/CONCOCT/scripts/RPSBLAST.sh -f MAG8.SU-M110-DCMD.faa -p -c 32 -r 1

Now we assign COGs and genes to contigs using one of these scripts:

cd $COMPLEXSIMWD/Annotate
python /home/rprops/DESMAN/scripts/ExtractCogs.py -b MAG8.out --cdd_cog_file /home/rprops/CONCOCT/scgs/cdd_to_cog.tsv -g MAG8.SU-M110-DCMD.gff > MAG8.SU-M110-DCMD.cogs
python /home/rprops/DESMAN/scripts/ExtractGenes.py -g MAG8.SU-M110-DCMD.gff > MAG8.SU-M110-DCMD.genes
cd ..

python /home/rprops/DESMAN/scripts/Lengths.py -i MAG8.SU-M110-DCMD.faa > MAG8.SU-M110-DCMD.len

grep ">" MAG8.SU-M110-DCMD-simplified.fa | sed 's/>//g' > MAG8.SU-M110-DCMD_contigs.txt
/home/rprops/StrainMetaSim/scripts/AddLengths.pl MAG8.SU-M110-DCMD.len < MAG8.SU-M110-DCMD_contigs.txt > MAG8.SU-M110-DCMD_contigs.tsv
mkdir SplitBam/${cluster}
```

# Run DESMAN