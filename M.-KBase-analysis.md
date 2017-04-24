# Pangenome analysis in `Kbase`
1. Import genomes after annotation with IMG by downloading the annotation data. You must first convert the `.fna` and `.gff` to a new `Genbank` file (the one provided by IMG is not compatible with `Kbase`). Use this [script](https://github.com/chapmanb/bcbb/blob/master/gff/Scripts/gff/gff_to_genbank.py) to do this. Must have `python-anaconda2` and `Biopython 1.6` installed.
```
gff_to_genbank.py 121960.assembled.gff 121960.assembled.fna
```
