We run the separate steps because otherwise we end of with sequence IDs that are useless to link to the contig IDs. Handy for visualisation through visbin for example.
```
phylosift search --threads 40 --debug --continue --output phylosift_contigs_3000 ../contigs/removed_3000/final_contigs_c10K_3000_filtered.fa > phylosift.log 2> phylosift.err
phylosift align --threads 40 --debug --continue --output phylosift_contigs_3000 ../contigs/removed_3000/final_contigs_c10K_3000_filtered.fa >> phylosift.log 2> phylosift.err
phylosift place --threads 40 --debug --continue --output phylosift_contigs_3000 ../contigs/removed_3000/final_contigs_c10K_3000_filtered.fa >> phylosift.log 2> phylosift.err
phylosift name --threads 40 --debug --besthit --continue --output phylosift_contigs_3000 ../contigs/removed_3000/final_contigs_c10K_3000_filtered.fa >> phylosift.log 2> phylosift.err
phylosift summarize --threads 40 --debug --continue --output phylosift_contigs_3000 ../contigs/removed_3000/final_contigs_c10K_3000_filtered.fa >> phylosift.log 2> phylosift.err
```