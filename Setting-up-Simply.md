### Linux

Using Simply on Linux systems requires the following software to be installed:

* GCC. Simply has been tested with GCC 5.2, but it will likely work with all versions of GCC >= 4.3. In addition, the code should be compatible with the Intel C++ compiler although I'm not able to verify this.
* Python 2.7 (or newer) or 3.5 (or newer). Simply has been tested with Python 2.7.11 and 3.5.1, but older versions of the 2.x and 3.x branches may work as well.
* An MPI implementation. Simply has been tested with OpenMPI, but should work with other MPI implementations as well.

Obtaining and installing these software packages differs which each Linux distribution, so I cannot provide instructions for this.

With the above packages installed, copy the file `Makefile-GCC`in `./simulator/Makefiles/` to `./simulator/` and rename the file to `Makefile`. You can finally make some adjustments to the compiler settings contained in the Makefile, but typically this should not be necessary. The use of GCC's auto-vectorization capabilities is expected to give a performance boost, though this is yet to be tested.

Use of Clang/LLVM is not supported but is likely to be possible, provided you are able to configure the MPI wrapper accordingly.

### Windows

Using Simply on Windows systems (Windows 7 or newer) requires the following software to be installed:

* Microsoft Visual Studio 2015. The Community and Express editions ([link](https://www.visualstudio.com/vs-2015-product-editions)) should both work. Which of these versions to use depends on the type of use (the Community Edition having some limitations in corporate use). Use of VS2015 update 3 is highly recommended. In addition to the Visual Studio C++ Compiler, the code should be compatible with the Intel C++ compiler although I'm not able to verify this.
* Python 2.7 (or newer) or 3.5 (or newer). Simply has been tested with Python 2.7.11 and 3.5.1, but older versions of the 2.x and 3.x branches may work as well. Python can be obtained from [here](https://www.python.org/downloads/).
* An MPI implementation. For Windows, the only MPI implementation I can recommend is Microsoft's as Intel's implementation isn't available for free. MS-MPI v7.1 can be obtained from the [Microsoft Download Center](https://www.microsoft.com/en-us/download/details.aspx?id=52981). Both packages, _MSMpiSetup.exe_ and _msmpisdk.msi_, should be installed (to their default locations).

With the above installed, copy the file `Makefile-MSVC` in `.\simulator\Makefiles\` to `.\simulator\` and rename the file to `Makefile`. Finally, open the Makefile in a text editor and check if the paths specified at the top of the file are correct. If you installed Visual Studio and MS-MPI to their default folders the paths should be correct.

Note: if your CPU supports AVX or AVX2 instructions, you may instead use the file `Makefile-MSVC-AVX` or `Makefile-MSVC-AVX2`. This will compile Simply with AVX or AVX2 support, respectively. The use of AVX instructions give a very slight performance improvement. However, a much more noticeable improvement will be obtained from the use of AVX2 instructions (as the time evolution step can be vectorized more efficiently in this case).

In theory, it should be possible to use MinGW-w64 as a compiler as well. However, setting this up takes some effort as linking applications to MS-MPI with MinGW-w64 is far from straightforward. I've never attempted to do this myself. I do know that some (outdated?) instructions on how to achieve this float around on the Internet, so if you're interested you may have look at these.