### Input structure

Simply's input files structure makes use of groups which contain all data. Each group starts with a line that states `begin <groupname>` and ends with a line that states `end <groupname>`. In between these lines, the rules for data layout are very strict. Outside of groups, the user can write whatever they want as these lines are ignored. Lines of data can contain only alphanumerical characters as well as a few special characters such as the underscore. Words/values may be separated by any number of spaces and/or tabs.

The following group names are accepted by Simply:

* `general` -- contains global options such as the particle count, maximum wall time, switches for certain functionality, etc.
* `molecules` -- provides a list of all species used in the calculation
* `reactions` -- provides a list of all reactions taking place in the calculation
* `rates` -- provides a list of all reaction rate constants
* `freevolume` -- contains data regarding the free volume of the system (used for calculating certain types of rate constants)
* `enthalpies` -- provides a list of reaction enthalpies (used for simulating heat generation)

Names of species, reactions, and reaction rates must be unique. A reaction and a rate constant can, for example, not both be named _propagation_.

An overview of the input accepted for each group is presented below.


### General group

The general group accepts only options that are structured as follows:

    <option>   <value>

Available options are as follows:

    particlecount      An integer that specifies the number of particles in the 
                       calculation. This option is required and has no default.

    monomernames       A list of all species in the 'molecules' group that count as 
                       monomer and that is used to differentiate between monomer and 
                       other 'simple' molecules. An addition reaction of a monomer to 
                       a polymer will Simply consider to be propagation (=chain growth) 
                       while the addition of non-monomeric species (such as a RAFT agent) 
                       is not. Multiple species must be separated with commas.

    seed               An integer that is used to seed the pseudorandom number generator. Changing the seed
                       will cause the outcome of the simulation to change. There is no default; in absence
                       of a specified value, a seed will be chosen at random (the process's PID will be used).

    syncmethod
    syncsimtime
    syncevents
    

### Molecules group

Placeholder

### Reactions group

Placeholder

### Rates group

Placeholder

### Enthalpies group

Placeholder