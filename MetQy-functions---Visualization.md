
* plot_heatmap

* plot_scatter_byFactors
* plot_scatter
* plot_sunburst

```
> library(MetQy)
> data(data_example_sunburst)
> data(data_example_sunburst_fill_by)

# Simplest plot using count data.
> plot_data <- plot_sunburst(sunbust_data,WIDTH = 8,HEIGHT = 8,Filename = "plot_sunburst.pdf") # WIDTH scales text size
```
![plot_sunburst.pdf](https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_sunburst.pdf)

```
# Specify values to be used for outer ring (lowest level) and change legend name accordingly
> plot_data <- plot_sunburst(data_example_sunburst,centerLabel = "Org A",fill_by = data_example_sunburst_fill_by,outer_text = F,legend_name = "fill_by",WIDTH = 8,HEIGHT = 8,Filename = "plot_sunburst_fill_by.pdf")
```
![plot_sunburst_fill_by.pdf](https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_sunburst_fill_by.pdf)
```
# Also fill inner rings (levels) according to the mean values determined by fill_by.
> plot_data <- plot_sunburst(data_example_sunburst,centerLabel = "Org A",fill_by = data_example_sunburst_fill_by,fill_by_mean = T,outer_text = F,legend_name = "fill_by",WIDTH = 8,HEIGHT = 8,Filename = "plot_sunburst_fill_by_mean.pdf")
```
![plot_sunburst_fill_by_mean.pdf](https://github.com/OSS-Lab/MetQy/blob/master/fig/plot_sunburst_fill_by_mean.pdf)

* plot_variance_boxplot
