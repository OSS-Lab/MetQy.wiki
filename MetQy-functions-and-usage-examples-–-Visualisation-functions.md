The visualisation family of functions is designed to facilitate the analysis primarily of the output of the _query_genomes_to_modules_ function, which generates a matrix of [_mcf_](https://github.com/OSS-Lab/MetQy/wiki/KEGG-databases-description/_edit#kegg-module-definition) values for the genomes and modules analysed. 

MetQy features five visualisation functions:
* [_plot_heatmap_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Visualisation-functions#plot_heatmap) <img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_heatmap_ordered.png" width="100"/>
* [_plot_scatter_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Visualisation-functions#plot_scatter) <img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_scatter.png" width="100"/>
* [_plot_scatter_byFactors_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Visualisation-functions#plot_scatter_byFactors) <img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_scatter_byFactors_random.png" width="100"/>
* [_plot_sunburst_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Visualisation-functions#plot_sunburst) <img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_sunburst_fill_by.png" width="120"/>
* [_plot_variance_boxplot_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Visualisation-functions#plot_variance_boxplot) <img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_variance_boxplot.png" width="100"/>

_See below for example code._

Note that the function [_analysis_genomes_module_output_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions---Analysis/#analysis_genomes_module_output) processes the output from [_query_genomes_to_modules_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions---Query#query_genomes_to_modules) and uses all visualisation functions (except _plot_sunburst_).
***

# _plot_heatmap_
Function useful to visualise the output from [_query_genomes_to_modules_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions---Query).
```
> data(data_example_moduleIDs)
> data(data_example_genomeIDs)

# Calculate the module completion fraction (mcf) for the genomes and modules contained in the data objects above.
> OUT <- query_genomes_to_modules(data_example_genomeIDs,MODULE_ID = data_example_moduleIDs)

# Make a heatmap of the mcf output from query_genomes_to_modules.
> p <- plot_heatmap(OUT$MATRIX,ORDER_MATRIX = F,Filename = "plot_heatmap.png")
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_heatmap.png" width="500"/>

```
# Reorder rows and columns according to the dendrogram resulting from hierarchical clustering (same data). 
p <- plot_heatmap(OUT$MATRIX,ORDER_MATRIX = T,Filename = "plot_heatmap_ordered.png")
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_heatmap_ordered.png" width="500"/>

***
# _plot_scatter_
Function useful to visualise a scatter plot made of categorical or string variables associated with numeric values. 
```
> plot_data_example <- data.frame("Groups"=LETTERS[1:12],
                                "Factor"=c(rep(1,4),rep(2,4),rep(3,4)),
                                "Value"=runif(12,-10,10),stringsAsFactors = FALSE)

> p1 <- plot_scatter(plot_data_example,Filename = "plot_scatter.png",Width = 4,Height = 3)
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_scatter.png" width="500"/>

```
# Separate based on the "Factor" column
> p2 <- plot_scatter(plot_data_example,colBy = 2,Filename = "plot_scatter_colBy.png",Width = 4,Height = 3)
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_scatter_colBy.png" width="500"/>

```
# Change plot order to be according to the numeric value
> plot_data_example_ordered <- plot_data_example[order(plot_data_example$Value),]
> p3 <- plot_scatter(plot_data_example_ordered,Filename = "plot_scatter_ordered.png",Width = 4,Height = 3)
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_scatter_ordered.png" width="500"/>

***
# _plot_scatter_byFactors_

```
> data(data_example_moduleIDs)
> data(data_example_genomeIDs)
# length(data_example_genomeIDs) # [1] 25

# Calculate the module completion fraction (mcf) for the genomes and modules contained in the data objects above.
> OUT         <- query_genomes_to_modules(data_example_genomeIDs,MODULE_ID = data_example_moduleIDs)

# GET PCA
> pca <- prcomp(OUT$MATRIX)
# Make boxplots of the mcf output from query_genomes_to_modules
> this_FACTOR <- rep(LETTERS[1:5],length(data_example_genomeIDs)/5)
> plot_output <- plot_scatter_byFactors(pca$x[,1:2],FACTOR = this_FACTOR,factor_labs = "random",Filename = "plot_scatter_byFactors.png")
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_scatter_byFactors_random.png" width="500"/>

```
# NAs are ommitted, so a single group can be contrasted with overall data
this_FACTOR <- c(rep(NA,20),rep(LETTERS[1],5))
plot_output <- plot_scatter_byFactors(pca$x[,1:2],FACTOR = this_FACTOR,factor_labs = "group_A",Filename = "plot_scatter_byFactors_single.png")

```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_scatter_byFactors_single_group_A.png" width="500"/>

***
# _plot_sunburst_
Function useful to visualise the output from [_query_genomes_to_modules_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions---Query#query_genomes_to_modules).
```
> library(MetQy)
> data(data_example_sunburst)
> data(data_example_sunburst_fill_by)

# Simplest plot using count data (WIDTH scales text size)
> plot_data <- plot_sunburst(sunbust_data,WIDTH = 8,HEIGHT = 8,Filename = "plot_sunburst.png")
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_sunburst.png" width="500"/>

```
# Specify values to be used for outer ring (lowest level) and change legend name accordingly
> plot_data <- plot_sunburst(data_example_sunburst,centerLabel = "Org A",fill_by = data_example_sunburst_fill_by, legend_name = "fill_by",WIDTH = 8,HEIGHT = 8,Filename = "plot_sunburst_fill_by.pdf")
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_sunburst_fill_by.png" width="500"/>

```
# Also fill inner rings (levels) according to the mean values determined by fill_by.
> plot_data <- plot_sunburst(data_example_sunburst,centerLabel = "Org A",fill_by = data_example_sunburst_fill_by,fill_by_mean = T, legend_name = "fill_by",WIDTH = 8,HEIGHT = 8,Filename = "plot_sunburst_fill_by_mean.pdf")
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_sunburst_fill_by_mean.png" width="500"/>

***
# _plot_variance_boxplot_

```
# Retrieve example data
> data(data_example_moduleIDs)
> data(data_example_genomeIDs)

# Calculate the module completion fraction (mcf) for the genomes and modules contained in the data objects above.
> OUT         <- query_genomes_to_modules(data_example_genomeIDs,MODULE_ID = data_example_moduleIDs)

# Make boxplots of the mcf output from query_genomes_to_modules
> p <- plot_variance_boxplot(OUT$MATRIX,xLabs_angle = F,Filename = "plot_variance_boxplot.png",Width = 4,Height = 2)
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_variance_boxplot.png" width="500"/>
