There are 4 banks of 16k of ram available to the z80’s address space.   Each of of four banks can be independently* switched out to point at different 16k portions of the 512k of ram.

*The sysrom and basic consume some portion of these four banks.  Switching them out will make them inaccessible.