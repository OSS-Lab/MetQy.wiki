
* plot_heatmap

* plot_scatter_byFactors
* plot_scatter
* plot_sunburst

```
> library(MetQy)
> data(data_example_sunburst)
> data(data_example_sunburst_fill_by)

# Simplest plot using count data.
> plot_data <- plot_sunburst(sunbust_data,WIDTH = 8) # WIDTH scales text size

# Specify values to be used for outer ring (lowest level) and change legend name accordingly
> plot_data <- plot_sunburst(data_example_sunburst,centerLabel = "AA",fill_by = data_example_sunburst_fill_by,outer_text = F,WIDTH = 8,legend_name = "fill_by")

# Also fill inner rings (levels) according to the mean values determined by fill_by.
> plot_data <- plot_sunburst(data_example_sunburst,centerLabel = "AA",fill_by = data_example_sunburst_fill_by,fill_by_mean = T,outer_text = F,WIDTH = 8,legend_name = "fill_by")

```
* plot_variance_boxplot
