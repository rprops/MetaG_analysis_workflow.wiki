# Format files
We apply the DESMAN pipeline to a single Metagenome Assembled Genome (MAG) of interest. We cannot start from the IMG formatted fasta file as the read mapping usually was performed with the original contig fasta file. Will need mapping file from IMG to associate variant positions to annotated contigs. Code is adapted from the [DESMAN tutorial](https://github.com/chrisquince/StrainMetaSim).

Make sure you have the `ipython` debugger (`ipdb`) installed:
NOTE June 2019: this is no longer needed, bug resolved.
```
pip install --user ipdb
```

**Notice:** If the `AddLengths.pl` script returns wrongly formatted file e.g., not something like `contig_x 1 1293` then run `dos2unix *`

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

# Infer accessory genomes

```
# Then we collate the count files together filtering to genes greater than 500bp:
python /home/rprops/DESMAN/scripts/ExtractCountFreqGenes.py -g ../../Genome/MAG8.SU-M110-DCMD.genes ../../SplitBam/ReadcountFilter --output_file Cluster_esc3.freq 

# The -g flag here tells the script to expect gene positions in a slightly different format to the cog file used above. 
# Now we find variants again, this time insisting on a minimum frequency of 3% and not filtering on sample coverage:
mkdir VariantsAll
cd VariantsAll
mv ../Cluster_esc3.freq .
python /home/rprops/DESMAN/desman/Variant_Filter.py Cluster_esc3.freq -m 0.0 -v 0.03
cd ..

# To assign contigs we also need individual gene coverages, for consistency we generate these from the aggregated count files:
cd VariantsAll
python /home/rprops/DESMAN/scripts/CalcGeneCov.py Cluster_esc3.freq > Cluster_esc3_gene_cov.csv

# Get list of core COGs:
cut -d"," -f5 ../../../Genome/MAG8.SU-M110-DCMD_core.cogs > MAG8.SU-M110-DCMD_core_genes.txt

# Calculate coverage on core genes:
python /home/rprops/DESMAN/scripts/CalcDelta.py Cluster_esc3_gene_cov.csv MAG8.SU-M110-DCMD_core_genes.txt MAG8.SU-M110-DCMD_core

# Then we run the gene/contig assignment algorithm.
export SEL_RUN=../MAG8_scg_F_10_5
nohup python /home/rprops/DESMAN/desman/GeneAssign.py MAG8.SU-M110-DCMD_coremean_sd_df.csv $SEL_RUN/Gamma_star.csv Cluster_esc3_gene_cov.csv $SEL_RUN/Eta_star.csv -m 20 -v outputsel_var.csv -o MAG8.SU-M110-DCMD --assign_tau > MAG8.SU-M110-DCMD.cout&

```

This should generate the following output files.

*_log_file.txt: A log file

*eta_df.csv: The assignments from NMF unmanipulated useful for identifying multicopy genes.

*etaD_df.csv: As above but discretised NMF predictions.

*etaS_df.csv: Predictions from the Gibbs sampler selecting run with maximum log posterior.

*etaM_df.csv: Mean log posterior predictions from Gibbs sampler.