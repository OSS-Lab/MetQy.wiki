# MetQy - metabolic query 

MetQy is a R package to ease interfacing with the Kyoto Encyclopedia of Genes and Genomes ([KEGG](http://www.genome.jp/kegg/)) database to query metabolic functions of genes and genomes. As discussed in detail in the associated paper (see above), MetQy can be used to convert key parts of the data contained in the KEGG database into R data structures, and perform analyses on this data. 

<!--- Below we provide a simple example of how MetQy can be used to analyze a set of given genomes for the presence of a set of given metabolic capabilities (i.e. modules).--->

## Using MetQy
### CITE US
Please cite:
```
    Andrea Martinez-Vernon, Fred Farrell, Orkun Soyer. MetQy: an R package to query metabolic functions of genes and genomes. 
        bioRxiv - https://www.biorxiv.org/content/early/2017/11/16/215525
```
https://www.biorxiv.org/content/early/2017/11/16/215525

### Commercial use
MetQy is a free software for academic purposes. If interested in commercial  use, please read the [LICENCE](https://github.com/OSS-Lab/MetQy/blob/master/LICENCE) and contact [Warwick Ventures](mailto:ventures@warwick.ac.uk)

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

## Use of KEGG data
MetQy contains in-built KEGG data (downloaded 20/02/2018) which is hidden from the user, in compliance with the KEGG FTP licence. Users with FTP access can use the [parsing](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Parsing-functions) functions to process the KEGG database files and to provide up-to-date information to the  [query](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Query-functions) functions.


## For more information and usage examples visit the links below.