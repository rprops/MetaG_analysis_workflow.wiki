Paper: http://biorxiv.org/content/early/2016/05/14/053462  
This is a genomic signature based approach.

Go in directory of installed CLARKS version and run the following to download the NCBI/Refseq databases. Make sure to provide the link to where the databases should be stored (empty directory). Unfortunately, everything has to be run from the CLARKS directory, so cd in there first.

```
cd /home/rprops/CLARKSCV1.2.3
./set_targets.sh /scratch/vdenef_fluxm/rprops/DESMAN/databases bacteria --species
./classify_metagenome.sh -O /scratch/vdenef_fluxm/rprops/DESMAN/metaG/data/contigs/removed_1000/final_contigs_c10K_1000_filtered.fa -R /scratch/vdenef_fluxm/rprops/DESMAN/metaG/data/contigs/CLARKS_tax_class/result_1000 -n 40 --ldm
./buildSpacedDB.sh
./classify_metagenome.sh -O /scratch/vdenef_fluxm/rprops/DESMAN/metaG/data/contigs/removed_1000/final_contigs_c10K_1000_filtered.fa -R /scratch/vdenef_fluxm/rprops/DESMAN/metaG/data/contigs/CLARKS_tax_class/result_1000 --spaced -n 40 -m 0 --ldm
```
__From the manual:__

*In general case (when the user selects bacteria, viruses and/or human), 
if the directory <DIR_DB/> is empty, then the script will download all
the selected database(s) and also data of the taxonomy tree, from NCBI.
Once the sequences are found or downloaded in the directory, the script will build 
the targets for a given taxonomy rank. The default taxonomy rank is species.*

*In the current release, the user can choose between six ranks (species to phylum):
--species (the default value), --genus, --family, --order, --class or --phylum.*

*Indeed, the strength of CLARK is to be able to classify quickly and accurately 
metagenomic samples by using only one taxonomy rank. So as a general rule when 
classifying metagenomic reads: 
Consider first the genus or species rank, then if a high proportion of reads 
cannot be classified, reset your targets definition at a higher taxonomy rank 
(e.g., family or phylum).*

*Once set_targets.sh is finished, the user can proceed to the step II. However, if 
the user wants to modify the selected databases and/or taxonomy rank, then he/she will 
need to run again set_targets.sh with updated parameters before proceeding to step II.*