## The LC-3 ISA 
The choice of the LC-3 ISA Architecture came from the vast availability of docs 
and resources in the open source community, together with the rather simplicity
of the overall architecture. Both properties made the choice ideal for the author's
purpose, which was all about getting a deeper understanding of how an actual 
virtual machine is actually built on the host system, in all its flavours from a
basic interpreter as the Java Virtual Machine to the most complexes one as a 
QEMU/KVM instance.

As an example, here is a sample description of an ADD operation in the LC-3 ISA
Architecture, in both Register mode and Immediate mode:

    Register mode (Mode bit 0):
    
    15          Dest    Src1   Mode       Src2  0
    |-------------------------------------------|
    | 0 0 0 1 | D D D | A A A | 0 | 0 0 | B B B |
    |-------------------------------------------|
   
    D D D = 3-bit Destination Register
    A A A = 3-bit Source 1 Register
    B B B = 3-bit Source 2 Register
    
    Immediate mode (Mode bit 1):
    
    15          Dest    Src1  Mode  Immediate   0
    |-------------------------------------------|
    | 0 0 0 1 | D D D | A A A | 1 | I I I I I   |
    |-------------------------------------------|
    
    D D D = 3-bit Destination Register
    A A A = 3-bit Source 1 Register
    I I I I I = 5-bit Immediate Value Two's Complement Integer
    
    NOTE: The immediate value must be sign extended


In the project repository, you can find a .pdf document describing the whole 
LC-3 ISA Architecture. It is stored inside the "resources" folder.

## Instructions virtualization and implementation
Every instruction has been encoded through an "uint16_t", since it is 
guaranteed to be a 16-bit long unsigned integer value, regardless of the host
machine in which the VM is being run. Similarly, the instruction fields are
parsed through bit shifting operators, and storing the result of the shifting
operation in a "uint8_t" field, which is the smaller data type for which
we can be sure it is going to represent a byte-long unsigned integer value.
The host machine takes care to zero-extend the 3 bit-parsed REGISTER, the
4-bit parsed OPCODE or the 5-bit parsed "immediate value two's complement 
integer" value into the bigger uint8_t type.  

## Memory virtualization and implementation
The LC-3 System memory hardware has been emulated through an user defined
struct. This struct is composed of an array of uint16_t type, whose length 
is defined through the macro CPU_REG_NUM and is corresponding to the actual 
number of registers in a real LC-3 System memory hardware. The registry number
address can be seen as an offset in this array. The RAM memory is also emulated 
through an array of uint16_t type, whose length is computed through the macro 
MEM_16BIT, set to the maximum size of the LC-3 System memory hardware, corresponding 
to 65536 bits or 8,0 GB.

CPU registers have been defined through an enumeration. This enumeration is 
defined with constants whose numerical values are equal to the binary addresses 
of the registers in a real LC-3 System. Those enum values can be used as offset 
in an array of "registers" type, in order to simulate a registry memory access 
from an instruction.

## File exchange