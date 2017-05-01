# 1. Compute ANI between bins with `pyani`
Get it from [here](https://github.com/widdowquinn/pyani). 

Then run it as such (Make sure to have `ncbi-blast` and `python3` loaded):
(you can also use [mummer](https://github.com/gmarcais/mummer/blob/master/INSTALL.md) to do this with `-m ANIm`)
```
average_nucleotide_identity.py -i bins -o bins/ANIb_output -m ANIb -g -v 2>&1 >error.log
```
with `bins` being your bin folder, `ANI_output` the output folder, `ANIb` being one of the four methods of ANI computation, and `-g` requesting for heatmap plot. `-v` runs it in verbose mode so that the `error.log` gets directed all this info.

# 2. Visualize with better heatmap
You can then use this R batch script (heatmap_ANI.R) to generate a prettier and more clear heatmap of the ANI. You need the `ggplot2` and `reshape` packages installed.
```R
Rscript heatmap_ANI.R path/to/ANIb_percentage_identity.tab
```
```R
#!/usr/bin/env Rscript
library("ggplot2")
library("reshape")

userprefs <- commandArgs(trailingOnly = TRUE)
file_name <- userprefs[1]

# read file
data.ANI <- read.table(file_name)

# cluster and order matrix
row.order <- hclust(dist(data.ANI))$order # clustering
col.order <- hclust(dist(t(data.ANI)))$order
dat_new <- data.ANI[row.order, col.order] # re-order matrix accoring to clustering

# melt to dataframe
df_molten_dat <- melt(as.matrix(dat_new)) # reshape into dataframe
names(df_molten_dat)[c(1:3)] <- c("bin1", "bin2", "ANI")

# make plot
p1 <- ggplot(data = df_molten_dat,
       aes(x = bin1, y = bin2, fill = ANI)) + 
  geom_raster() +
  scale_fill_distiller(palette = "RdYlBu", limits=c(0.9, 1)) +
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Clustered ggplot heatmap")+
  geom_text(aes(label = round(ANI, 2)))+
  theme(axis.title=element_text(size=16), strip.text.x=element_text(size=16),
        legend.title=element_text(size=15), legend.text=element_text(size=14),
        axis.text = element_text(size=14), title=element_text(size=20),
        strip.background=element_rect(fill=adjustcolor("lightgray",0.2))
  )

# export plot
png("Heatmap_ANI_highres.png", width=15, height=15, units="in", pointsize=12, res=500)
p1
dev.off()
```
Example output:
![heatmap_ani_highres](https://cloud.githubusercontent.com/assets/19682548/25191058/4e652a9a-24fc-11e7-8921-75088aa6d7b7.png)


# 3. Extract redundant bins
This script requires you to have `reshape2` and `dplyr` installed. This script also requires the output file from `Checkm` (`lineage_wf` command) in order to add completeness estimates to the output file. Example usage to extract bin comparisons that have an `ANI` of 90% and an alignment coverage of 75%:

```R
Rscript extract_ANI_bins.R path/to/ANIb_percentage_identity.tab path/to/ANIb_alignment_coverage.tab path/to/checkm.stats.tsv 0.90 0.75
```

```R
#!/usr/bin/env Rscript
userprefs <- commandArgs(trailingOnly = TRUE)
file_ANI <- userprefs[1]
file_cov <- userprefs[2]
file_checkm <- userprefs[3]
ANI_thres <- as.numeric(userprefs[4])
cov_thres <- as.numeric(userprefs[5])

# read data
df_ANI <- read.table(file_ANI, stringsAsFactors = FALSE)
df_cov <- read.table(file_cov, stringsAsFactors = FALSE)
df_checkm <- read.table(file_checkm, stringsAsFactors = FALSE, skip = 5,
                        quote=NULL, comment='',
                        skipNul = TRUE)
df_checkm <- df_checkm[, c(1,2,13,14,15)]
df_checkm1 <- df_checkm
colnames(df_checkm1) <- c("bin1", "taxonomy", "completeness.bin1", "redundancy.bin1", "strain.hetero.bin1")
df_checkm2 <- df_checkm[ , c(1,3,4,5)]
colnames(df_checkm2) <- c("bin2", "completeness.bin2", "redundancy.bin2", "strain.hetero.bin2")

# to long format
df_molten_ANI <- reshape2::melt(as.matrix(df_ANI))
df_molten_cov <- reshape2::melt(as.matrix(df_cov))

# Make interaction factor level for merging data
df_molten_ANI$interaction <- paste(df_molten_ANI$Var1, " - ", df_molten_ANI$Var2)
df_molten_cov$interaction <- paste(df_molten_cov$Var1, " - ", df_molten_cov$Var2)

# Remove self comparisons
df_molten_ANI <- df_molten_ANI[df_molten_ANI$Var1 != df_molten_ANI$Var2, ]
df_molten_cov <- df_molten_cov[df_molten_cov$Var1 != df_molten_cov$Var2, ]
df_molten_ANI <- droplevels(df_molten_ANI)
df_molten_cov <- droplevels(df_molten_cov)

# Merge coverage and ANI data
df_molten_total <- dplyr::inner_join(df_molten_ANI, df_molten_cov, by = "interaction")
df_molten_total <- df_molten_total[, c(4,3,7,1,2)]
colnames(df_molten_total) <- c("Comparison", "ANI", "Coverage", "bin1", "bin2")

# Merge this data with the Checkm output
df_molten_total <- dplyr::inner_join(df_molten_total, df_checkm1, by = "bin1")
df_molten_total <- dplyr::inner_join(df_molten_total, df_checkm2, by = "bin2")

# Remove bins that do not meet user-specified thresholds
df_molten_total_redundant <- df_molten_total[df_molten_total$ANI > ANI_thres & 
                                               df_molten_total$Coverage > cov_thres, ]

# Export final dataframe
write.csv(df_molten_total_redundant, paste("redundant_bins_ANI.", ANI_thres,"_COV.", cov_thres, ".csv", sep = ""), quote = FALSE,
          row.names = FALSE)

# Plot
p1 <- ggplot(data = df_molten_total_redundant,
             aes(x = bin1, y = bin2, fill = ANI)) + 
  geom_raster() +
  scale_fill_distiller(palette = "RdYlBu", limits=c(0.9, 1)) +
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Heatmap of redundant bins")+
  geom_text(aes(label = round(ANI, 2)))+
  theme(axis.title=element_text(size=16), strip.text.x=element_text(size=16),
        legend.title=element_text(size=15), legend.text=element_text(size=14),
        axis.text = element_text(size=14), title=element_text(size=20),
        strip.background=element_rect(fill=adjustcolor("lightgray",0.2))
  )

ggplot(data = df_molten_total_redundant,
             aes(x = bin1, y = completeness.bin1, fill = completeness.bin2)) + 
  geom_point(shape = 21, size = 4) +
  scale_fill_distiller(palette = "RdYlBu", limits=c(10, 100)) +
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  theme(axis.title=element_text(size=16), strip.text.x=element_text(size=16),
        legend.title=element_text(size=15), legend.text=element_text(size=14),
        axis.text = element_text(size=14), title=element_text(size=20),
        strip.background=element_rect(fill=adjustcolor("lightgray",0.2))
  )
# export plot
png("Heatmap_ANI_redundant.png", width=15, height=15, units="in", pointsize=12, res=500)
p1
dev.off()
```