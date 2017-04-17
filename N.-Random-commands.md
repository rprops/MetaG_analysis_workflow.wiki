# 1. Compute ANI between bins with `pyani`
Get it from [here](https://github.com/widdowquinn/pyani)

Then run it as such:
```
average_nucleotide_identity.py -i bins -o bins/ANIb_output -m ANIb -g -v 2>&1 >error.log
```
with `bins` being your bin folder, `ANI_output` the output folder, `ANIb` being on of the four methods of ANI computation, and `-g` requesting for heatmap plot. `-v` runs it in verbose mode so that the `error.log` gets directed all this info.