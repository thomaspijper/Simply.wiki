### Using the generator program

The generator program converts the plain text input file into a C header file. Using it is simple: just run the generator with the `generateCode.py` file and input the name of the input file. If the input file does not reside in the same folder as `generateCode.py`, the path should be specified as well. The generator program will then create a file named `genpolymer.h`, which is the C header file required to compile the simulator program.

`generateCode.py` accepts the following optional command line options:

    -i <input_file>      Specifies the name (optionally including the path)
                         of the input file.
    -i <output_file>     Specifies the name (optionally including the path)
                         of the output file. Note that the file should be 
                         ultimately be called genpolymer.h, otherwise the
                         simulator program will not compile successfully.
    -f                   Forces the output file to be overwritten if it
                         already exists.
    -v                   Verbose mode. The generator program will print
                         all data it extracted from the input file.

### Compiling the simulator program

Placeholder

### Using the simulator program

Placeholder

### Output

Placeholder
