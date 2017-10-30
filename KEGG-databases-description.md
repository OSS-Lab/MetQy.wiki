 MetQy relies mainly on three KEGG databases for analyzing physiological functions: KEGG orthology, module and genome. 
 KEGG orthology contains information on individual genes and their functional orthologs, where individual orthologs are identified by a unique K number. 
 KEGG genome is a repository of complete genomes identified by a unique T number and by a 3-4 letter code (Kanehisa 2017). These genomes are annotated for their gene content using KEGG orthology (i.e. K numbers), with 99.9% of the annotated genomes come from the RefSeq and GenBank databases. Finally, KEGG module is an expert-curated database that groups K numbers into _modules_. There are four types of modules: 
 * _pathway modules_ refer to functional units in KEGG metabolic pathway maps, 
 * _structural complexes_ refer to molecular machines or complexes,
 * _functional sets_ describe other essential sets, and 
 * _signature modules_ are groups of genes associated with a phenotype. [http://www.genome.jp/kegg/module.html]{http://www.genome.jp/kegg/module.html}).
 Examples of modules are those for the TCA cycle, nitrogen assimilation or methane oxidation.

 Each KEGG module is defined by a logical expression of the involved KEGG orthologs. For example, the cysteine biosynthesis module (M00021) is composed of the genes K00640 AND (K01738 OR K12339 OR K13034 OR K17069), which consists of two blocks (space-delimited). The modular, block-based definition of modules facilitates the evaluation of whether a genome contains a given module by assessing each module block. Here, we define the _module completeness fraction_ (mcf) for each module, which is calculated as the number of fully complete blocks divided by the total number of blocks. 
 A genome with a complete gene set would result in a mcf of 1. 
 A genome containing all necessary genes for all the blocks to be complete wo, which can be calculated at. 
 Since the evaluation takes place at the level of blocks, the number of blocks that are complete can be calculated. 

