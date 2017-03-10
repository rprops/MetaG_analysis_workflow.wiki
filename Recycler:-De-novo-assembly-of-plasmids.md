Paper can be found [here](https://academic.oup.com/bioinformatics/article/33/4/475/2623362/Recycler-an-algorithm-for-detecting-plasmids-from)  
Install (requires python-anaconda2/201607 loaded)
```
git clone https://github.com/rozovr/Recycler.git
cd Recycler
python setup.py install --user
```
Can only be used with **Megahit** or **SPAdes** assemblies. E.g., `k99.contigs.fa`
```
# Create graph file
megahit_toolkit contig2fastg 99 k99.contigs.fa > k99.fastg
# Turn to node fasta
make_fasta_from_fastg.py -g k99.fastg 
# Map reads + format into specific bam
bwa index k99.nodes.fasta
bwa mem ./Assembly/k99.nodes.fasta R1.fastq R2.fastq | samtools view -buS - > reads_pe.bam
samtools view -bF 0x0800 reads_pe.bam > reads_pe_primary.bam
samtools sort reads_pe_primary.bam > reads_pe_primary.sort.bam
samtools index reads_pe_primary.sort.bam
# Run recycle
recycle.py -g k99.fastg -k 99 -b reads_pe_primary.sort.bam -i False
```

We can then functionally annotate the genes on the reconstructed plasmids. We use Prokka for this:
```
prokka k99.cycs.fasta --outdir prokka --norrna --notrna --metagenome --cpus 20
```
The output from Prokka (requires `Bioperl  1.006002` or higher) can then directly be used in Krona for evaluation of the functional genes.
```
```
Then annotate the enzymes (EC numbers) using the list of all enzymes found in the genbank file and use rest-style KEGG API to generate names from EC numbers:
```
# Code from here: http://userweb.eng.gla.ac.uk/umer.ijaz/bioinformatics/annotation.html#ONELINERS
for i in $(awk '/EC_number/{print gensub(" +/EC_number=\"(.*)\"","\\1","g")}'  PROKKA_02242017.gbk | sort | uniq); do echo $(curl -s http://rest.kegg.jp/find/enzyme/$i) | awk '{$1=$1"\t"}1'>> enzymes.list; done 

# Annotate with KEGG Ortholog (KO) groups
for i in $(awk '/EC_number/{print gensub(" +/EC_number=\"(.*)\"","\\1","g")}'  PROKKA_02242017.gbk | sort | uniq); do echo $(curl -s http://rest.kegg.jp/link/ko/ec:$i | grep -Po '(?<=ko:).*' | sed -e "s/K/ko:K/g") | xargs -n 1 | xargs -I {} curl -s http://rest.kegg.jp/find/ko/{} | awk -v k=$i '{print "ec:"k"\t"$0}' >> enzymes.ko.list; done 

# Predicted reactions associated with KO groups
for i in $(awk '/EC_number/{print gensub(" +/EC_number=\"(.*)\"","\\1","g")}'  PROKKA_02242017.gbk | sort | uniq); do echo $(curl -s http://rest.kegg.jp/link/reaction/ec:$i | grep -Po '(?<=rn:).*') | xargs -n 1 | xargs -I {} curl -s http://rest.kegg.jp/find/reaction/rn:{} | awk -v k=$i '{print "ec:"k"\t"$0}' >> reactions.list; done 
```

```
prodigal -i k99.cycs.fasta -a k99.cycs.faa -d k99.cycs.fna -f gff -p meta -o k99.cycs.gff
diamond blastp -p 20 -d /nfs/vdenef-lab/Shared/Ruben/databases_metaG/NR_diamond/nr_new.dmnd -q k99.cycs.faa -a k99.cycs --max-target-seqs 1 > d.out
diamond view -a k99.cycs.daa -o k99.cycs_nr.m8
```