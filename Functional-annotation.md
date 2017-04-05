# Analysing IMG output

Make sure to have [MinPath](http://omics.informatics.indiana.edu/MinPath/) installed.

Add Minpath to `.bashrc`
```
PATH=$PATH:"/home/usr/MinPath"
```
Before running type:
```
export MinPath=/home/rprops/MinPath
```

Format `.EC` file from IMG annotation and run `MinPath`.
```
awk -F "\t" '{print $1 "\t" $3}' 121832.assembled.EC > for_MinPath.ec
sed -i "s/EC://g" for_MinPath.ec
MinPath1.2.py -any for_MinPath.ec -map /home/rprops/MinPath/data/ec2path -report report.metacyc.minpath
```
