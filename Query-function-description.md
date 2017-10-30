# Metabolic query functions
The _query_ family of functions allow the user to query the KEGG data structures in a systematic (and automated) way. These functions rely on built--in formatted KEGG data (downloaded in July 2017) that is not directly accessible by the user, but feature optional arguments that allow users to provide up--to--date data (by using the _parsing_ functions on KEGG FTP data) or their own data structures. Within user--provided data, advanced users can also define and evaluate custom--made KEGG-style modules. Additional query functions can be readily developed by the users, allowing expansion of MetQy.
MetQy features five query functions for key functional analyses:

## _query_genomes_to_modules_
_query_genomes_to_modules_ evaluates module completeness against a gene set and calculates the $mcf$. The input consists of specifying KEGG module(s) to evaluate across given genome(s), which can be specified by either (1) KEGG genome identifier(s) (T number(s) or 3-4 letter code(s)), (2) organism name(s), or (3) set(s) of genes (either K or Enzyme Commission (EC) numbers). 
In the first two cases, the built--in KEGG data are used to retrieve the gene content for the genome(s). Note that specifying the organism name may result in multiple genomes being matched and analyzed automatically. The main output of this function constitutes a matrix of the genome T number(s) (rows) and the module ID(s) matching the query (columns) containing the $mcf$. 

While the implementation of '_query_genomes_to_modules_' function is similar to KEGG mapper (a web interface tool that performs a similar task ([http://www.genome.jp/kegg/mapper.html](http://www.genome.jp/kegg/mapper.html); Kanehisa 2017)), there are several key features that are different.
First, the KEGG Mapper's web interface does not allow for module-specific evaluation nor for automation of the analysis. Our implementation allows for specific KEGG modules to be evaluated, given their ID, name and/or class. 
It also provides the capacity to determine the $mcf$ of a module, rather than only identifying modules that are complete or that have one block missing.
Finally, as EC numbers are widely used in systems biology, we used the KEGG orthology to translate the K number--based module definitions to EC number--based module definitions. This allows for module evaluation based on both K and EC numbers.

## _query_modules_to_genomes_
_query_module_to_genomes_ determines the KEGG genome(s) that have user-specified module(s) that are complete above a $mcf$ threshold (defaults to $1$, i.e. complete). The output is a matrix with the module ID(s) (columns) and KEGG genome T number(s) (rows) containing the corresponding $mfc$.

## _query_genes_to_modules_
_query_gene_to_modules_determines those KEGG modules that feature specific user-specified gene(s). The output is a data frame containing the modules (and their description) that contain the specified gene. 

## _query_genes_to_genomes_
_query_genes_to_genomes_ determines which KEGG genomes contain user-specified gene(s). The output is a binary matrix showing the presence/absence of each of the user-specified gene(s) (in rows) against the user-specified genome(s)
(in columns).

Given a genome (or set of genes), _query_missingGenes_from_module_ determines the missing gene(s) (K or EC numbers) that would be required to have a complete KEGG module within that genome (or gene set). The user input to the function constitutes of either a KEGG genome identifier (T number or 3-4 letter code) or a set of genes (either K numbers or EC numbers). If a KEGG genome identifier is provided, the built-in KEGG data are used to retrieve the gene content for that genome. The function output consists of a data frame with (1) the KEGG module structure highlighting the missing genes within each block with an asterisk, (2) the absence or presence of each block with a binary indicator (see above for block presence/absence criteria) and (3) the list of missing genes. 

# REFERENCES
Kanehisa, M. et al., 2017. KEGG: new perspectives on genomes, pathways, diseases and drugs. Nucleic Acids Research, 45(D1), pp.D353–D361.
