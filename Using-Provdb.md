# Table of Contents 
- [Starting Off](#starting-off)
- [Traversal](#traversal)
  - [Advancing](#advancing)
  - [Reversing](#reversing)
  - [Stepping In](#stepping-in)
  - [Stepping Out](#stepping-out)
- [Gathering Info](#gathering-info)
  - [Identifying Current Position](#identifying-current-position)
  - [Identifying Current Variables](#identifying-current-variables)
  - [Printing A Variable's Value](#printing-a-variable's-value)
  - [Checking A Variable's Lineage](#checking-a-variable's-lineage)
  - [Searching Error Messages on Stack Overflow](#searching-error-messages-on-stack-overflow)

## Starting Off

Once you install the 'provdebug' package, a new command should be available from the terminal, provdb. To start debugging run the following.

```{bash}
provdb -f prov.json
```
The file 'prov.json' can be any file that follows the end-to-end-provenance language level provenance format. You *must* provide a file to the debugger; otherwise, it cannot work. Once the program has started, the debugger begins at the earliest possible point in the provenance. 

From here, a few options are available. First, you can traverse through the reconstructed program using a similar interface to a traditional debugger. Additionally, you can query the debugger core for other information using special commands. 

## Traversal
### Advancing
Type `n` or `next` to advance by a single procedure.

```{bash}
1.1. foo <- 5
>n
1.3. bar <- foo * 6
```

### Reversing
Type `b` or `back` to reverse by a single procedure.

```{bash}
1.3. bar <- foo * 6
>b
1.1. foo <- 5
```

### Stepping In
Type `s` or `step` to step into a block of code.

```{bash}
1.3. source ("auxScript.R")
>s
2.1. xyz <- 50
```


### Stepping Out
Type `o` or `out` to step out of a block of code (if possible).

```{bash}
2.1. xyz <- 50
>o
1.3. source ("auxScript.R")
```

## Gathering Info

### Identifying current position
Type `i` or `info` to identify your current position.

```{bash}
>i
1.3. source ("auxScript.R")
```

### Identifying Current Variables
Type `v` or `vars` to identify all the variables that currently exist in the reconstruction.

```{bash}
>v
['foo']
```
### Printing A Variable's Value
Type 'p' or 'print' and then a variable's name to see its value. Multiple variables can be passed to this command if they are entered with spaces separating them.

### Checking A Variable's Lineage
Type 'l' or 'lineage' and then a variable's name to see its lineage. Multiple variables can be passed to this command if they are entered with spaces separating them.

### Searching Error Messages on Stack Overflow
Type 'so' or 'search' to search a script's error message on Stack Overflow. A list of similar titles will be returned to you. To look at one of them, type in the corresponding number to the title, and it will open in your default browser. 
