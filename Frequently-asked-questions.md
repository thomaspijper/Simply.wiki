**How can I choose a suitable system size (particle count)?**

That is probably the most often asked question in kinetic Monte Carlo simulations. My advice is to observe the least occurring reactions and least numerous species. If these are not significantly affected by an increase in system size, you _likely_ have chosen a size large enough to lead to accurate results.

**What is the optimal synchronization interval?**

First, it is important to restate that synchronization is also the time at which output is written to the output files. So, if you would like to observe the evolution of your system in detail, you should set the synchronization interval small.

For nodes which make use of the same system memory (SMP systems), I expect the overhead of the synchronization step to be rather small, so a small sync interval should not impair computational speed significantly here. Frequent synchronization will make results more accurate, so for these systems it might be better to sync often. However, for nodes which do not share memory (such as those that communicate over InfiniBand), I expect the overhead to be larger, especially with large particle counts. For such systems, excessive synchronization may have a detrimental on computational speed. I advice you to perform some tests with your particular system. In addition, the [paper by Barner-Kowollik and co-workers](https://www.cse.unsw.edu.au/~chak/project/polysim/) (which describes the design of paraPolySim, on which this project is based) provides some good pointers on this. 

**How can I simulate reactions involving more than two reactants or products?**

Simulating a reaction that gives three products is easily done by splitting the reaction up in two reactions and using an intermediate species with an extremely short lifetime. 

    <reactant1>  +  <reactant2>  ->  <product1>  +  <product2>  +  <product3>

can be written as:

    <reactant1>  +  <reactant2>  ->  <product1>  +  <productX>
    <productX>                   ->  <product2>  +  <product3>

whereby the second reaction has a very high reaction rate (causing the intermediary _productX_ to be used up immediately after formation).

A reaction with three reactants takes more effort though. In reality, trimolecular reaction are very rare, so you should be able to write up any such reaction as two separate bimolecular reactions. However, adjusting the rate constants accordingly is, I believe, complicated.

**Is Simply capable of simulating other chemical processes?**

Simply does not exclusively have to be used for simulating polymerizations. However, you will always need to specify one or more species as monomer. This does not affect results though as this information is only used for the monomer audit. During simulation, the monomer audit will likely give false feedback, but this can be safely ignored.

**How's the use of SIMD instructions possible given the serial execution nature of the kMC algorithm?**

Although the algorithm itself it indeed serial in nature, it uses large amounts of data that can be calculated in advance. For example, with Simply random numbers are not calculated when needed but retrieved from a large array that filled at the start of the calculation (and that is renewed when all numbers have been used up). The dSFMT library generates random numbers using SSE2 instructions, generating two numbers at the same time and thus providing an efficient way to fill this array. Other parts of the code are not (yet) explicitly vectorized but are instead optimized so that the compiler is able to auto-vectorization these. The natural logarithm of the (0,1] random used for time evolution, for example, can be vectorized to make use of SSE2 or AVX2 instructions.

It should be noted though that auto-vectorization on Linux (GCC) has not yet been properly tested and is thus not enabled by default. Auto-vectorization with GCC is scheduled for the v1.0 release. (In the meantime, you can of course experiment with this yourself.)

**Does Simply benefit from Hyper-threading?**

It is reported that Simply benefits from Hyper-threading, though the exact speed-up depends on your processor type.

**Can I compile Simply as a 32-bit application instead of a 64-bit one?**

Although I do not support it, compiling the simulator program as 32-bit may work. I have not tested this.

**Will Simply run on systems other than Linux and Windows?**

I expect Simply to work on BSD systems but have not tried. Please let me know if you have tested this. In addition, Simply could work on OS X/macOS systems though some minor code modifications to the C code will be needed.