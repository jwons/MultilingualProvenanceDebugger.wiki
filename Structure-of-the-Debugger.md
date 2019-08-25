# Structure of the Debugger
## Table of Contents 
- [Overview](#overview)
- [ProvDebug Core](#provdebug-core)
  - [Parse](#parse)
  - [Graph](#graph)
  - [ProvDebug](#provdebug)
  - [ProvBrowser](#provbrowser)
- [provdb](#provdb)

## Overview

This debugger at its simplest has a core set of modules, referred to as the ProvDebug Core. The ProvDebug Core is contained within a package called provdebug. A command-line interface, provdb, is also included which uses this package. It is built entirely using the functions available from the ProvDebug Core. However, anyone who uses the provdebug package can write their own interface (command-line or GUI) using the same functions that provdb does.

![](images/pvdiagram.jpg)

## ProvDebug Core

ProvDebug Core consists of four modules, Parse, Graph, ProvDebug, and ProvBrowser. Nothing in the ProvDebug Core will take any user input or print to the screen. It is meant to be used by an interface. 

### Parse

Within ProvDebug Core, the provenance exists as sets of pandas data frames. The Parse class reads the prov.json files created from a provenance collection tool. It cleans the json by removing prefixes and comments and then loads it into memory. A 'master list' of all the rows of all the data frames store the provenance. A set of methods are defined which give access to specific nodes or edges. Methods are defined for receiving the environment data, libraries used, scripts called, procedure nodes, data nodes, function nodes, procedure to procedure edges, procedure to data edges, data to procedure edges, and function to procedure edges.

### Graph

To allow users to explore the lineage of their variables, the nodes from the provenance are converted to a [networkx](https://networkx.github.io/) graph. This graph can then be explored using a depth-first search to find how variables interact in the script. 

### ProvDebug

ProvDebug is the collection of functions that utilize both Parse and Graph to reveal useful information from provenance. These functions can be used by importing the package and calling them from within a script, through the provdb command-line interface included in this package, or to be used when writing a new interface for the debugger. The functions included here relate to information *not* used for recreating and traversing through the original program. This module includes type checking, an error lineage tracing, searching errors on stack overflow, exploring variable lineage, and checking variables at a given line. 

### ProvBrowser

ProvBrowser is the collection of functions utilized specifically for recreating and traversing the execution captured by provenance. This module handles all of the logic required to keep track of the user's position as well as move them so it appears to them they are using a more traditional debugger. It provides the capability to advance forward by a procedure node, step into control structures (that are captured within the provenance), step out of structures, get the names of all variables at the current location, and print the value of a variable at the current location. 

## provdb

provdb is the command-line interface for this debugger. It makes use of the entire ProvDebug Core to create a debugging similar to more traditional command-line debuggers such as gdb or pdb. This module handles all of the user input and calling the functions in the ProvDebug Core. To see how the interface works visit the [[Using Provdb|Using Provdb]] page. 