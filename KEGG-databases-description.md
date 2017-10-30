MetQy relies mainly on three KEGG databases for analyzing physiological functions: KEGG orthology, module and genome. 

## KEGG orthology
KEGG orthology contains information on individual genes and their functional orthologs, where individual orthologs are identified by a unique K number. 

## KEGG genome 
KEGG genome is a repository of complete genomes identified by a unique T number and by a 3-4 letter code (Kanehisa 2017). These genomes are annotated for their gene content using KEGG orthology (i.e. K numbers), with 99.9% of the annotated genomes come from the RefSeq and GenBank databases. 

## KEGG module
_Modified from http://www.kegg.jp/kegg/module.html_
Finally, KEGG module is an expert-curated database that groups K numbers into _modules_. There are four types of modules: 
 * _pathway modules_ refer to functional units in KEGG metabolic pathway maps, 
 * _structural complexes_ refer to molecular machines or complexes,
 * _functional sets_ describe other essential sets, and 
 * _signature modules_ are groups of genes associated with a phenotype. 
 Examples of modules are those for the TCA cycle, nitrogen assimilation or methane oxidation.
Visit http://www.genome.jp/kegg/module.html for more details.

 Each KEGG module is defined by a logical expression of the involved KEGG orthologs. For example, the cysteine biosynthesis module (M00021) is composed of the genes K00640 AND (K01738 OR K12339 OR K13034 OR K17069), which consists of two blocks (space-delimited). The modular, block-based definition of modules facilitates the evaluation of whether a genome contains a given module by assessing each module block. Here, we define the _module completeness fraction_ (mcf) for each module, which is calculated as the number of fully complete blocks divided by the total number of blocks. A genome with a complete gene set would result in a mcf of 1. 

# REFERENCES
* Kanehisa, M. et al., 2017. KEGG: new perspectives on genomes, pathways, diseases and drugs. Nucleic Acids Research, 45(D1), pp.D353–D361.
* 

