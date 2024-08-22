> [!WARNING]
> BASIC programs (machine language subroutines) should never write to the memory banking I/O ports. The plusBASIC interpreter requires memory to be in a specific configuration and will crash if the expected RAM page is not mapped into each memory bank. plusBASIC automatically manages page swapping and all memory related statements and functions have options to access paged RAM. 



There are 4 banks of 16k of ram available to the z80’s address space.   Each of of four banks can be independently* switched out to point at different 16k portions of the 512k of ram.

*The sysrom and basic consume some portion of these four banks.  Switching them out will make them inaccessible.