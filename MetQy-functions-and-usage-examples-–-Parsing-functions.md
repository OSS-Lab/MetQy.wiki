The _parsing_ functions allow users with current KEGG FTP access to increase the usability of the KEGG databases and to provide up-to-date data to the _query_ family of functions. As per KEGG's license, these data are hidden from the user and can only be accessed by MetQy functions, allowing direct usage of MetQy as downloaded. 

MetQy features two generic parsing functions that deal with the two main KEGG file types: 
* [_parseKEGG_file_](
https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Parsing-functions#parseKEGG_file) - files without extension
* [_parseKEGG_file.list_](
https://github.com/OSS-Lab/MetQy/wiki/MetQy-functions-and-usage-examples-%E2%80%93-Parsing-functions#parsekegg_filelist) - _'.list'_ files 

MetQy also contains file-specific functions that use these. 


***
# _parseKEGG_file_
_parseKEGG_file_ automatically detects the entry types of the KEGG data and transforms these into variables, stored in an **R** data frame.

### _parseKEGG_ database specific functions
MetQy contains six KEGG database-specific functions that use _parseKEGG_file_ to generate **R** data frames followed by a series of data formatting steps specific to the KEGG database. 

These functions are called _parseKEGG_ followed by the specific KEGG database name:
* _parseKEGG_compound_
* _parseKEGG_enzyme_
* _parseKEGG_genome_
* _parseKEGG_ko_
* _parseKEGG_module_ 
* _parseKEGG_reaction_

There is also an umbrella function, **_parseKEGG_execute_all_**, that allows automatic execution of these individual parsing functions (and those described in the next section).

### Usage example
```
> KEGG_path <- "~/KEGG" # MODIFY TO KEGG PARENT FOLDER!

# The parent folder should contain the following (KEGG FTP structure):    
#	brite/
#	genes/
#	ligand/
#	medicus/
#	module/
#	pathway/
#	README.kegg
#	RELEASE
#	xml/
> compound_reference_table <- parseKEGG_compound(KEGG_path)
# A .txt file is written to "output/" (relative to current working directory)
```

***
# _parseKEGG_file.list_
_parseKEGG_file.list_ transforms the file containing the relationship between two KEGG database entries in form of a binary matrix, where a **1** indicates the relationship between the two entries (**0** means no relationship). 
For example, the mapping between K numbers and EC numbers is contained in the _ko_enzyme.list_ file and shows which K numbers correspond to which EC numbers. 

### _parseKEGG_file.list_ database specific functions
MetQy contains two KEGG file-specific functions that use _parseKEGG_file.list_ to generate **R** data frames. 

These functions are called _parseKEGG_ followed by the specific KEGG file name (not including extension):
* _parseKEGG_ko_enzyme_ (relationship between KEGG orthologs and EC numbers)
* _parseKEGG_ko_reaction_ (relationship between KEGG orthologs and KEGG reactions)

There is also an umbrella function, **_parseKEGG_execute_all_**, that allows automatic execution of these two parsing functions along with the ones mentioned before.

### Usage example
```
> KEGG_path     <- "~/KEGG" # MODIFY TO KEGG PARENT FOLDER!
> ko_enzyme_map <- parseKEGG_ko_enzyme(KEGG_path)
# A .txt file (tab separated) is written to output/ (relative to current working directory)
```
