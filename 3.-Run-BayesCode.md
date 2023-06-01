To get the help of the program and the possible options, type:
```bash
nodemutsel --help
```

Basic usage for _BayesCode_ is (from the _BayesCode_ root folder):
```bash
nodemutsel -t <path to tree file> -a <path to alignment file> [options...] <name of run>
```
The name of the run is a string which is used to create files to store the results of the run.
Note that the name of the run must be at the very end of the command.

To restart a chain that was aborted, you just need to give the name of the chain:
```bash
nodemutsel <name of run>
```

The global options are:
```
-a <string>,  --alignment <string>
 (required) File path to alignment (PHYLIP format).

-t <string>,  --tree <string>
 (required) File path to the tree (NHX format).

--force
 Overwrite existing output files.

--until <int> (default: -1)
 Maximum number of (saved) iterations (-1 means unlimited).

--every <int> (default: 1)
 Number of MCMC iterations between two saved point in the trace.
```

To read a chain, you need to give the name of the chain to the sister program `read`:
```bash
readnodemutsel --burnin 1000 --until 2000 --every 1 --trace <name of run>
```
The global options for `read` are:
```
--burnin <int>
 Number of MCMC iterations for the burn-in.

--until <int>
 Maximum number of (saved) iterations (-1 means unlimited).

--every <int>
 Number of MCMC iterations between two saved point in the trace.
 
--trace (default: false)
 Recompute the trace.
```