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

Values may be given in normal or scientific notation.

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
                       while the addition of nonmonomeric species (such as a RAFT agent) 
                       is not. Multiple species must be separated with commas.

    seed               An integer that is used to seed the random number generator.
                       Changing the seed will cause the result of the simulation to 
                       change. There is no default; in absence of a specified value, a 
                       seed will be chosen at random (the process's PID will be used).

    moments            A flag which can be used to control the calculation of the 
                       moments of the distribution, the number-averaged and weight-
                       averaged chain lengths, and polydispersity index. Allowed values
                       are 0 and 1. The default is 0, meaning these parameters are not
                       calculated unless needed for the calculation of rate constants.
                       A value of 1 causes these parameters to be always calculated.
                       The calculation of these parameters gives a small increase in
                       computational overhead.

    syncmethod
    syncsimtime
    syncevents         Three keywords that are used to determine the how often 
                       synchronization takes place. During synchronization, particles
                       are redistributed between the different processes (a cyber-
                       equivalent of stirring) and output is written to screen and 
                       files. 'syncmethod' can have one of two values: 'simtime'
                       and 'events'. The default is 'simtime', which causes
                       synchronization to take at a certain interval of simulated
                       time (not wall time). 'events' causes synchronization to
                       take places after a certain number of reaction events have
                       taken place. 'synctime' is an integer that specifies the
                       interval in seconds (default is 5). 'syncevents' is an
                       integer that specified the interval in events (default is
                       500000 or 5e+5).

    maxwalltime        An integer that specifies the maximum computational (wall)
                       time, in minutes. When the wall time has been exceeded,
                       the simulation will be ended after the next synchronization.
                       The default value is 0, meaning the simulation will not end
                       until it is complete.

    maxsimtime
    maxevents
    maxconversion      Three options that specify when the simulation is complete.
                       'maxsimtime' (integer) specifies the maximum simulation 
                       time, 'maxevents' (integer) the maximum number of events,
                       and 'maxconversion' (float) the maximum fraction of
                       monomer that has been used up. The simulation is considered
                       complete when all three criteria have been met. Each has a 
                       default value of 0.

    temperature        A float that specifies the temperature of the simulation, in
                       Kelvin. It also serves as the base temperature to which
                       the system will try to relax by cooling down (or heating up)
                       if a 'coolingrate' is specified. There is no default value.

    coolingrate        The constant 'r' in the formula dT*exp(-rt), which is used
                       to determine how fast a system relaxes to its base temperature.
                       There is no default value.

    starttemperature   A float that specifies the initial temperature of the 
                       simulation (which may differ from the base temperature).
                       A 'coolingrate' must be specified when using this option.
                       There is no default value.

    heatcapacity       A float that specifies tThe heat capacity of the system, in 
                       kJ/mol. This is used when simulating reaction heating.

    longchainsupport   A flag which can be used to increase the maximum allowed
                       chain length from 65,536 to 4,294,967,295. Allowed values
                       are 0 (= 65,536 max) and (= 4,294,967,295 max). The 
                       default is 0. A value of 1 will cause Simply to use twice
                       as much system memory.

    freevolume
    recalcconversion   Two options which are internally controlled and should
                       not be specified by the user.




                       

                       
    

### Molecules group

Placeholder

### Reactions group

Placeholder

### Rates group

Placeholder

### Enthalpies group

Placeholder