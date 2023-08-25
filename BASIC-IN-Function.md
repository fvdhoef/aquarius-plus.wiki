# IN

**TYPE:** _USB BASIC_ system function

***

**FORMAT:** IN ( _port_ )

**Action:** Reads a byte from the I/O port specified by _port_.
  - _port_ is an expression that reduces to in integer in the range 0 to 255.

***Examples of keyword type:***

` PRINT IN(252) `
> Prints cassette port input status

` S=IN($FE) `
> Set variable S to Printer Ready status

***

**FORMAT:** IN ( _address_ )

**Action:** Reads a byte from the I/O port specified by east significant byte of *address*.
  - _address_ is an expression that reduces to in integer in the range -32768 to 32767.
  - Advanced: During the read, _address_ is put on the Z80 address bus.

***

_plusBASIC enhancement_

 - _address_ can be a 16 bit integer in the range -65535 and 65535 ($0000 to $FFFF).
