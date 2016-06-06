**Simply keeps informing me that the 'monomer audit' has failed**

The purpose of the monomer audit is to verify the consistency of the calculation. This is done by comparing the sum of the lengths of all polymer chains + the number of unreacted monomer particles with the number of monomer particles at the start of the calculation. If Simply finds an discrepancy, it assumes particles got lost during the calculation and informs the user. This may indicate a problem with one of Simply's processes, possibly due to hardware or MPI-related problems. However, if one has specified one or more reactions which consumes monomer particles without increasing polymer chain length, the monomer audit will be incorrect by design. In this case, the message can be safely ignored.

**When using MS-MPI, screen output of the different nodes gets mixed up**

This issue has so far only been observed with MS-MPI, not with some of the MPI implementations available on Linux. It is a purely cosmetic issue. No solution is currently available.