The _parsing_ functions allow users with current KEGG FTP access to increase the usability of the KEGG databases and to provide up-to-date data to the _query_ family of functions. As per KEGG's license, these data are hidden from the user and can only be accessed by MetQy functions, allowing direct usage of MetQy as downloaded. 

MetQy features two generic parsing functions that deal with the two main KEGG file types: files without extension (_parseKEGG_file_) and _.list_ files (_parseKEGG_file.list_). MetQy also contains file-specific functions that use these. 

# _parseKEGG_file.list_
\emph{parseKEGG\_file.list} transforms the relationship between two KEGG database entries in form of a binary matrix. 
For example, the mapping between K numbers and EC numbers is contained in the _ko_enzyme.list_ file and shows which K numbers correspond to which EC numbers. 

## Database specific function
The function _parseKEGG_ko_enzyme_ contains the path to this file within the KEGG FTP and translates the two column relationship into a binary matrix with the K numbers (rows) and EC numbers (columns), where a **1** indicates the relationship between them. 

_parseKEGG_ko_reaction_ does the same, but for the K numbers involved in KEGG reactions.

# _parseKEGG_file_
_parseKEGG_file_ automatically detects the entry types of the KEGG data and transforms these into variables, stored in an **R** data frame.

## Database specific function
MetQy contains six KEGG database-specific functions that use _parseKEGG_file_ to generate **R** data frames followed by a series of data formatting steps specific to the KEGG database. 
These functions are called _parseKEGG_ followed by the specific KEGG database name. 
Currently, they work on the following KEGG databases: __compound_,__enzyme_, __genome_, __ko_, __module_ and __reaction_. 

There is also an umbrella function, _parseKEGG_execute_all_, that allows automatic execution of these individual parsing functions.