# 1. Cleanup directories
This script goes through the directories in the current working directory and removes specific files. It first checks whether a specific file is present before removing other files. By changing the `-e` flag to `-d` it checks for the presence of a specific sub directory before removing the files with a designated pattern.
```
#!/bin/bash
set -e
for i in */; do
echo $i
cd $i
        # Check if file *R1.fastq exists
        if [ -e *.R1.fastq ]; then
        # Remove fastqs except the ones with the derep_scythe_sickle_ pattern
        ls *.fastq | grep -v "derep_scythe_sickle_*" | xargs rm
   fi
cd -
done
```

# 2. One-liners

Compress whole directory
```
tar -zcvf archive.tar.gz directory/ 
```

Read in lines from file and do something with them:
```
for sample in `cat SAMPLE_IDs`; do something; done
```

Rename fasta headers. This code will replace the header with contig_i with `i` going from `1` to number of contigs.
```
awk '/^>/{print ">contig_" ++i; next}{print}' < input.fasta > input-fixed.fasta
```