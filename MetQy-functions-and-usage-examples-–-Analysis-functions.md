[LinkedIn](https://www.linkedin.com/in/andrea-martinez-vernon/)

MetQy features three analysis functions:
* [_analysis_genomes_module_output_](
https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-–-Analysis-functions/#analysis_genomes_module_output)
* [_analysis_pca_mean_distance_calculation_](
https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-–-Analysis-functions/#analysis_pca_mean_distance_calculation)
* [_analysis_pca_mean_distance_grouping_](
https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-–-Analysis-functions/#analysis_pca_mean_distance_grouping)

***
# _analysis_genomes_module_output_
This function performs a set of analyses/processes on the output of the [_query_genomes_to_modules_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Query-functions#query_genomes_to_modules) function. 
In particular, it performs:

(1) Module fraction completeness (mfc) visualization ([heatmap](
https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-–-Visualization-functions#plot_heatmap
)) of the [_query_genomes_to_modules_](
https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Query-functions#query_genomes_to_modules
) output;

(2) variance analysis to identify complete and absent modules,
as well as modules with zero variance (i.e. same fraction present across all modules);

(3) a principal component analysis (PCA) is done
and a plot of the cumulative variance and the first to principal components are generated.

When the argument _FACTOR_ is specified, a mean distance is calculated as a proxy for inner-group spread
(using as many dimensions as specified by the optional additional argument _nDim_, used by [_analysis_pca_mean_distance_grouping_](
https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Analysis-functions/#analysis_pca_mean_distance_grouping
)).

When the arguments _byGenus_ and/or _bySpecies_ are set to _TRUE_, steps 1 and 2 are then be applied in a genus-based and species-based manner, respectively, when organism's names are given.
In this instance, the average mfc for each module is used to represent the genus or
species, respectively.

Additionally, a LaTex report is generated It will be assumed that if \code{report_file} has a folder structure (identified by "\\") a path has been given.
Otherwise, the report will be written to \code{outPath}. If \code{report_file} is set to \code{NULL}, the report is not generated.

***
# _analysis_pca_mean_distance_calculation_
This function takes a set of coordinates from a matrix (N columns containing the coordinates and therefore N dimensions) and calculates the mean Euclidean distance between all points. 

The mean distance of **p** points is calculated by the sum of the individual Euclidean distances
divided by the total number of distances (given by **p*(p-1)/2**).

```
> library(MetQy)
> data(data_example_moduleIDs)
> data(data_example_genomeIDs)

# Calculate the module completion fraction (mcf) for the genomes and modules contained in the data objects above.
> OUT         <- query_genomes_to_modules(data_example_genomeIDs,MODULE_ID = data_example_moduleIDs)

> pca <- prcomp(OUT$MATRIX)
 
> mean_dist <- analysis_pca_mean_distance_calculation(pca$x)
# [1] 0.4805169
```

***
# _analysis_pca_mean_distance_grouping_
This function calculates the mean Euclidean distances (by calling [_analysis_pca_mean_distance_calculation_](
https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-–-Analysis-functions/#analysis_pca_mean_distance_calculation)) for each group specified by a grouping factor.
A plot of these distances is made using [_plot_scatter_](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Visualization-functions#plot_scatter)

```
> library(MetQy)
> data(data_example_moduleIDs)
> data(data_example_genomeIDs)

# Calculate the module completion fraction (mcf) for the genomes and modules contained in the data objects above.
> OUT         <- query_genomes_to_modules(data_example_genomeIDs,MODULE_ID = data_example_moduleIDs)

> pca <- prcomp(OUT$MATRIX)

# Group data
> this_FACTOR <- rep(LETTERS[1:5],length(data_example_genomeIDs)/5)
> mean_dist_output <- analysis_pca_mean_distance_grouping(pca$x,this_FACTOR,xLabs_angle = F,Width = 2, Height = 1.5,Filename = "plot_pca_scatter.png")
```
<img src="https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_pca_scatter_FACTOR.png" width="300"/>