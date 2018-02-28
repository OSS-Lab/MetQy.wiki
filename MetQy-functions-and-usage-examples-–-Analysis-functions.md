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


***
# _analysis_pca_mean_distance_grouping_