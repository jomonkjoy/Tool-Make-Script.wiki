## Read Design with dependencies automatically
Read design with dependencies automatically using _-autoread_ option with _analyze_ or _read_file_
## Read_file commmand
The _read_file_ command analyzes the design and translates it into a technology-independent (**GTECH**) design in a single step. _read_file_ command does not execute the _link_ command automatically
## Analyze and Elaborate command
1. _analyze_ command checks the design and reports errors. 
    * Reads an HDL source file
    * Checks for errors without building generic logic for the design
    * Creates HDL library objects in an HDL-independent intermediate format
    * Stores the intermediate files.
2. _elaborate_ command translates the design into a technology-independent design (**GTECH**) from the intermediate files produced during analysis.
    * Translates the design into a **GTECH** from the intermediate files produced during analysis
    * Allows changing of parameter values defined in the source code
    * Replaces the HDL arithmetic operators in the code with DesignWare components
    * Automatically executes the _link_ command, which resolves design references
## Running read_verilog and read_vhdl command
_read_verilog_ or _read_vhdl_ commands checks the code for correct syntax and build a generic technology (**GTECH**) netlist that Design Compiler uses to optimize the design.
## Linking Designs
The _link_ command uses the _link_library_ and _search_path_ system variables to connect design to all library components and its references.
