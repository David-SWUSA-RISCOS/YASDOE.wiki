h1. ARM YASDOE Shared Library Format:

The ARM shared library format is just a normal program file that calls Kern_RegisterLib to register itself as a library, then goes no-task resident.  Libraries use a table of branching instructions with each entry being 8-bytes (2 words) in size, and may optionally have a name table for functions in the library.

When a Library initializes as a library it calls Kern_RegisterLib with R0 holding the number of functions in the libraries branch table (maximum of 128), R1 holding the address of the end of the call table, and R1 holding the address of the name table (or 0 for no name table).  Most libraries do not provide a name table, instead expecting programmers to use headers that define the call offsets with defined constants.

Example of calling KernRegisterLib:

bc..    MOV R0, #FuncCount
    ADR R1, fnTable
    MOV R2, #0

p. If a name table is provided each entry is exactly 12-bytes and it must have at least as many entries as there are functions in the call table.

The call table is done by negative offset (hence why the address passed is the address immediately after the end of the call table).  Each entry in the call table is a LDR instruction that loads the value in the next word (8-bytes), this allows for simple patching for relocation as well as when overriding a call.