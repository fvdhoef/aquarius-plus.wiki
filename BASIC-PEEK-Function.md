# PEEK

**TYPE:** System Integer Function

***

**FORMAT:** PEEK ( _address_ )

Action: Returns an integer in the range of 0 to 255, which is read from a memory location. 
 - _address_ is a memory location which must be in the range of -65535 to 65535. 
   - If it isn't then the BASIC error message ?ILLEGAL QUANTITY occurs.

**Example of PEEK Function:**

  10 PRINT PEEK(13312) AND 15   (Returns value of screen border color)

***

**FORMAT:** PEEK! ( _address_ )

Action: As above, but returns an integer in the range of 0 to 65535.
 - The returned values is a 16 bit integer with the low 8 bits in _address_ and the high 8 bits in _address_ + 1.
 - `PEEK!(_address_)` is equivalent to 'PEEK(_address_)+256*PEEK(_address_+1)`.

**Example of PEEK! Function:**

` 5 A=PEEK!(14550) `
> Returns address of BASIC variable table

