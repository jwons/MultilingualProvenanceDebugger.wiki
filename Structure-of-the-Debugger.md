# Structure of the Debugger

This debugger at its simplest has a core set of modules, referred to as the ProvDebug Core. A command-line interface, provdb, is included in the provdebug package. It is built entirely using the functions available from the ProvDebug Core. However, anyone who uses the provdebug package can write their own interface (command-line or GUI) using the same functions that provdb does. 

## ProvDebug Core

ProvDebug Core consists of four modules, Parse, Graph, ProvDebug, and ProvBrowser. 

### Parse

Within ProvDebug Core, the provenance exists as sets of pandas data frames. The Parse class reads the prov.json files created from a provenance collection tool. It cleans the json by removing prefixs and comments and then loads it into memory. A 'master list' of all the rows of all the data frames store the provenance. A set of methods are defined which give access to specific nodes or edges. Methods are defined for receiving the environment data, libraries used, scripts called, procedure nodes, data nodes, function nodes, procedure to procedure edges, procedure to data edges, data to procedure edges, and function to procedure edges.

