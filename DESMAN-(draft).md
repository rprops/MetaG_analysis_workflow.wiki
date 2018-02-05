# Format files
We apply the DESMAN pipeline to a single Metagenome Assembled Genome (MAG) of interest. We cannot start from the IMG formatted fasta file as the read mapping usually was performed with the original contig fasta file. Will need mapping file from IMG to associate variant positions to annotated contigs. Code is adapted from the [DESMAN tutorial](https://github.com/chrisquince/StrainMetaSim).

Make sure you have the `ipython` debugger (`ipdb`) installed:
```
pip install --user ipdb
```


```
# Start by removing everything after first space in header of fasta file.
awk '{print $1}' MAG8.SU-M110-DCMD.fa > MAG8.SU-M110-DCMD-simplified.fa

# prodigal/2.6.3
prodigal -i MAG8.SU-M110-DCMD-simplified.fa -a MAG8.SU-M110-DCMD.faa -d MAG8.SU-M110-DCMD.genes.fa  -f gff -p single -o MAG8.SU-M110-DCMD.gff > p.out

# Have ncbi-blast and parallel loaded
export COGSDB_DIR=/scratch/vdenef_fluxm/rprops/DESMAN/DESMAN_MAG8/rpsblast_cog_db
/home/rprops/CONCOCT/scripts/RPSBLAST.sh -f MAG8.SU-M110-DCMD.faa -p -c 32 -r 1

Now we assign COGs and genes to contigs using one of these scripts:

# Annotate genes
cd $COMPLEXSIMWD/Annotate
python /home/rprops/DESMAN/scripts/ExtractCogs.py -b MAG8.out --cdd_cog_file /home/rprops/CONCOCT/scgs/cdd_to_cog.tsv -g MAG8.SU-M110-DCMD.gff > MAG8.SU-M110-DCMD.cogs
python /home/rprops/DESMAN/scripts/ExtractGenes.py -g MAG8.SU-M110-DCMD.gff > MAG8.SU-M110-DCMD.genes
cd ..

# Get contig lengths
python /home/rprops/DESMAN/scripts/Lengths.py -i MAG8.SU-M110-DCMD-simplified.fa > MAG8.SU-M110-DCMD.len

# Split bam files
grep ">" MAG8.SU-M110-DCMD-simplified.fa | sed 's/>//g' > MAG8.SU-M110-DCMD_contigs.txt
/home/rprops/StrainMetaSim/scripts/AddLengths.pl MAG8.SU-M110-DCMD.len < MAG8.SU-M110-DCMD_contigs.txt > MAG8.SU-M110-DCMD_contigs.tsv

mkdir SplitBam
```
Split bam files into MAG-specific bam files
```
#!/bin/bash
set -e

for sample_bam in `ls /scratch/vdenef_fluxm/rprops/DESMAN/metaG/vizbin_rebin_anvio_v230/map/*.sorted.bam`
do
        stub1=${sample_bam##*/}
        stub=${stub1%.sorted.bam}
        echo $stub
        samtools view -bhL MAG8.SU-M110-DCMD_contigs.tsv $sample_bam > ./SplitBam/${stub}.sorted.MAG8.bam
done
```

```
mkdir  ReadcountFilter
for bamfile in *.sorted.MAG8.bam
	do
        stub=${bamfile%.bam}
            
        echo $stub

        (samtools index $bamfile; bam-readcount -w 1 -q 20 -l "../MAG8.SU-M110-DCMD_contigs.tsv" -f ../MAG8.SU-M110-DCMD-simplified.fa $bamfile 2> ReadcountFilter/${stub}.err > ReadcountFilter/${stub}.cnt)&
    
	done
```

# Variant calling
```
# Get core COGs
/home/rprops/DESMAN/scripts/SelectContigsPos.pl /home/rprops/StrainMetaSim/config/cogs.txt < MAG8.SU-M110-DCMD.cogs > MAG8.SU-M110-DCMD_core.cogs

# Don't forget to zip .cnt files
gzip ./SplitBam/ReadcountFilter/*cnt

# Get frequency counts
python /home/rprops/DESMAN/scripts/ExtractCountFreqGenes.py MAG8.SU-M110-DCMD_core.cogs ./SplitBam/ReadcountFilter --output_file ./Variants/MAG8_scg.freq > ./Variants/MAG8.log.txt&
  

# Variant detection
cd Variants
# ipdb needs to be installed 
python /home/rprops/DESMAN/desman/Variant_Filter.py MAG8_scg.freq -p -o MAG8_scg -m 1.0 -f 25.0 -c -sf 0.80 -t 2.5 > MAG8_scg.freq.vout
```
# Run DESMAN  
* Make sure to have `gsl` and `ncbi-blast` loaded.

# Format for visualization of optimal number of strains
```
cat */fit.txt | cut -d"," -f2- > Dev.csv
sed -i '1iH,G,LP,Dev' Dev.csv 
```

# plot posterior deviance vs. number of strains
```
/home/rprops/DESMAN/scripts/PlotDev.R -l Dev.csv -o Dev.pdf
```

# Verify robust number of strains
```
python /home/rprops/DESMAN/scripts/resolvenhap.py ClusterEC
```