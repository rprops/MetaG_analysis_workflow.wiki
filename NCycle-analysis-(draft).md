# Context
These scripts can be used to check Nitrogen cycling genes in the translated nucleotide sequence of a MAG.
This is based on the database and code from this repo: 

### Preprocessing
Generate sample_info.tsv file for each MAG that contains the MAG name and the number protein sequences to blast.

```
#!/bin/bash
set -e

for MAG_list in `ls -d ./genes_refGen/*`
do
	MAG=${MAG_list##*/}
	echo $MAG
	grep ">" ${MAG_list}/${MAG}.faa | wc -l | awk -v mag_id="${MAG}" '{print mag_id"\t"$1}' > ${MAG_list}/sample_info.tsv
done
```

### Run Ncycle script for each MAG
We don't want resampling for to a minimum number of sequences so we run the script for each MAG separately.

```
#!/bin/bash
set -e

for sample in `cat samples_refGen.tsv`;
do
	echo $sample
	cp /home/rprops/NCyc/genes_refGen/${sample}/sample_info.tsv /home/rprops/NCyc/
	cp /home/rprops/NCyc/genes_refGen/${sample}/${sample}.faa /home/rprops/NCyc/
	perl /home/rprops/NCyc/NCycProfiler.PL -d .  -m diamond -f faa -s prot -si /home/rprops/NCyc/sample_info.tsv -o NCyc_${sample}.tsv
	rm ${sample}.faa sample_info.tsv ${sample}.diamond
done

```