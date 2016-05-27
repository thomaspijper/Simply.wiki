## What is Simply?

Simply is a kinetic Monte Carlo simulator for polymerization reactions. It is based on _paraPolySim_ by Barner-Kowollik and coworkers and consists of two separate programs. The first (‘generator’) is Python program that interprets the user-provided input file and translates it into a C header file. The second (‘simulator’) is the actual simulation engine, written in C. The C code, when combined with the generated header file, compiles into a executable that is highly optimized for the kinetic system that is to be simulated.

One important goal of the program is to maximize computational efficiency, which is achieved through a) detailed knowledge of the simulation already being available at compile time, b) an efficient parallelization scheme (which utilizes MPI), and c) a code design that minimizes the amount of operations needed for each iteration.

Simply can run on Linux as well as Windows.

## Capabilities and limitations

The simulation capabilities of Simply are as follows:
* simulation of various types reactions between singles molecules (incl. monomeric species), polymers, and multi-chain polymer complexes;
* simulation of various types of polymerization systems, such as simple bulk polymerization, RAFT, ATRP, etc.
* either generalized or explicit treatment of the chain lengths of individual polymeric species;
* simulation heating and cooling of the reaction mixture;
* the ability for the user to specify reaction rates that depend on additional variables, such as temperature, free volume, conversion, etc.

Limitations that should be emphasized are:
* for polymerizations with more than one monomer, Simply does not store the chain sequence of polymers;
* Simply cannot perform on-lattice kMC calculations. For a program that has such capabilities, please have a look at [kMClib](https://github.com/leetmaa/KMCLib).
