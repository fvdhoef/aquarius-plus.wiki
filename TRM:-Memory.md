> [!WARNING]
> BASIC programs (machine language subroutines) should never write to the memory banking I/O ports. The plusBASIC interpreter requires memory to be in a specific configuration and will crash if the expected RAM page is not mapped into each memory bank. plusBASIC automatically manages page swapping and all memory related statements and functions have options to access paged RAM. 

## Memory Banks

There are 4 banks of 16k of ram available to the z80’s address space.   Each of of four banks can be independently* switched out to point at different 16k portions of the 512k of ram.

| Bank |  Hexadecimal  |    Decimal    |
| :--: | :-----------: | ------------: |
|  0   | $0000 - $3FFF |     0 - 16383 |
|  1   | $4000 - $7FFF | 16384 - 32767 |
|  2   | $8000 - $BFFF | 32768 - 49151 |
|  3   | $C000 - $FFFF | 49152 - 65535 |

## RAM Pages

|  Page   |  Hex      | Description     |
| :-----: | :-------: | :-------------- |
|   0     |    $00    | Startup ROM     |
|   19    |    $13    | Cartridge port  |
|   20    |    $14    | Video RAM       |
|   21    |    $15    | Character RAM   |
| 32 - 63 | $20 - $3F | 512K System RAM |
