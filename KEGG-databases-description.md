MetQy relies mainly on three KEGG databases for analysing physiological functions: KEGG orthology, enzyme, module and genome. See below for brief descriptions. 

## Use of KEGG data
MetQy contains in-built KEGG data (downloaded 20/02/2018) which is hidden from the user, in compliance with the KEGG FTP licence. Users with FTP access can use the [parsing](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Parsing-functions) functions to process the KEGG database files and to provide up-to-date information to the  [query](https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Query-functions) functions.

MetQy includes the following data entries:

|DATABASE | NUMBER OF ENTRIES | NOTES|
|:---:|:---:|:---|
|KEGG orthology |21,800| |
|KEGG genome |5,244|Genomes without annotations were removed. Genomes _prn_ (T04692) and _con_ (T04096) are not included due to limitations of the Windows OS folder naming convention.|
|KEGG enzyme |6,087| |
|KEGG module |780| Modules M00611 to M00618 have been removed, as these have KEGG module definitions that involve other modules.|

# KEGG orthology
_Modified from http://www.kegg.jp/kegg/ko.html_

KEGG orthology contains information on individual genes and their functional orthologs, where individual orthologs are identified by a unique K number. 

# KEGG genome 
_Modified from http://www.kegg.jp/kegg/genome.html_

KEGG genome is a repository of complete genomes identified by a unique T number and by a 3-4 letter code (Kanehisa 2017). These genomes are annotated for their gene content using KEGG orthology (i.e. K numbers), with 99.9% of the annotated genomes come from the RefSeq and GenBank databases. 

<!--- The MetQy data includes 5,244 (last updated on 20/02/2018). Note that genomes without annotations were removed. Genomes _prn_ (T04692) and _con_ (T04096) are not included due to Windows OS folder naming convention limitations. --->

| KINGDOM | Number of genomes |
| :----: | :----: |
|Eukaryota | 434 |
|Bacteria |  4548|
|Archaea | 262 |

Enzyme Commission (EC) numbers have been mapped to KEGG orthologs (KOs). Hence, KEGG genomes also have both KEGG orthologs (K numbers) and EC numbers associated with them. 

#### EC numbers
The EC (Enzyme Commission) nomenclature consists of 4 numerical positions separated by periods (e.g. "1.10.3.9" or "6.5.1.3"). The first position refers to the enzyme class and can be one of 6: 

* EC **1** - Oxidoreductases	 
* EC **2** - Transferases	 
* EC **3** - Hydrolases	 
* EC **4** - Lyases	 
* EC **5** - Isomerases	 
* EC **6** - Ligases

The remaining positions provide more information, depending on the enzyme class. 

_See http://www.enzyme-database.org/class.php to investigate the classes, subclasses and sub-subclasses._

<!--- The MetQy KEGG enzyme data includes 6,087 (last updated on 20/02/2018). --->

# KEGG module
_Modified from http://www.kegg.jp/kegg/module.html_

Finally, KEGG module is an expert-curated database that groups K numbers into _modules_. 

There are four types of modules: 
 * _pathway modules_ refer to functional units in KEGG metabolic pathway maps, 
 * _structural complexes_ refer to molecular machines or complexes,
 * _functional sets_ describe other essential sets, and 
 * _signature modules_ are groups of genes associated with a phenotype. 

Examples of modules are those for the TCA cycle, nitrogen assimilation or methane oxidation.

<!--- The MetQy KEGG module data includes 780 (last updated on 20/02/2018). Modules M00611-M00618 have been removed, as these involve other modules in their KEGG module definition (see below). --->

## KEGG module definition
Each KEGG module is defined by a logical expression of the involved KEGG orthologs. For example, the cysteine biosynthesis module ([M00021](www.genome.jp/kegg-bin/show_module?map=M00021)) has two blocks, each composed of the following genes:

1. **K00640**
2. **K01738|K12339|K13034|K17069** 

_Note that the pipe_ (|) _denotes an **OR** operation. In other examples, the ampersand_ (&) _denotes an **AND** operation_

The block-based definition of modules facilitates the evaluation of whether a genome contains a given module by assessing each module block. Here, we define the _module completeness fraction_ (**_mcf_**) for each module, which is calculated as the number of fully complete blocks divided by the total number of blocks. A genome with a complete gene set would result in a **_mcf_** of 1. 

# REFERENCES
* Kanehisa, M. et al., 2017. KEGG: new perspectives on genomes, pathways, diseases and drugs. Nucleic Acids Research, 45(D1), pp.D353–D361.
* http://www.kegg.jp/kegg/ko.html
* http://www.kegg.jp/kegg/genome.html
* http://www.kegg.jp/kegg/module.html
