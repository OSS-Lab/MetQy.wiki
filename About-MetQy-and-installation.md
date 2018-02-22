# MetQy - metabolic query 

MetQy is a R package to ease interfacing with the Kyoto Encyclopedia of Genes and Genomes (KEGG) database to query metabolic functions of genes and genomes. Given a list of genes or an organism, it will return the set of functional modules possessed by an organism and their completeness.

## Using MetQy
### CITE US
Please cite:
```
    Andrea Martinez-Vernon, Fred Farrell, Orkun Soyer. MetQy: an R package to query metabolic functions of genes and genomes. 
        bioRxiv - https://www.biorxiv.org/content/early/2017/11/16/215525
```
https://www.biorxiv.org/content/early/2017/11/16/215525

### Commercial use
MetQy is a free software for academic purposes. If interested in commercial  use, please read the LICENCE and contact [Warwick Ventures](mailto:ventures@warwick.ac.uk)

## Installation
There are two ways of installing the package:

1. Run the following command within the R environment. Requires package `devtools`
    ```
    # install.packages("devtools") # Uncomment if not previously installed 
    
    # Install MetQy - required dependent packages are installed automatically
    devtools::install_github('OSS-Lab/MetQy',subdir = 'MetQy_1.0.1',dependencies = TRUE) # 
    ```
    
2. Download 'MetQy_1.0.1.tar.gz' and run the following commands within the R environment:
    ```
    # Manually install dependent packages - remove any that is already installed. Installing will replace local library.
    install.packages(c("dplyr","ggplot2","gsubfn","reshape2","xtable"))
    
    # Install MetQy
    install.packages('<path_to_directory>/MetQy_1.0.1.tar.gz',repos=NULL)
    library(MetQy)
    ```

3. Download 'MetQy_1.0.1.tgz' and run the following commands within the R environment:
    ```
    ## Note that this option might only be compatible with OS X. 
    
    # Manually install dependent packages - remove any that is already installed. Installing will replace local library.
    install.packages(c("dplyr","ggplot2","gsubfn","reshape2","xtable"))
    
    # Install MetQy
    install.packages('<path_to_directory>/MetQy_1.0.1.tgz',repos=NULL)  # QUICKER
    library(MetQy)
    ```
 
## For more information and usage examples visit
[KEGG databases description](https://github.com/OSS-Lab/MetQy/wiki/KEGG-databases-description)

[MetQy functions - Query](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions---Query)

[MetQy functions - Parsing](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions---Parsing)

[MetQy functions - Visualization](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions---Visualization)

[MetQy functions - Analysis](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions---Analysis)
