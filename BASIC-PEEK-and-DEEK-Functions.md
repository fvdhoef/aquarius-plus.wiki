# PEEK

**TYPE:** [_BASIC_ System Function](BASIC-Statement-and-Function-Types)

**FORMAT:** PEEK ( _address_ )

Action: The PEEK function is used to read a one-byte (8-bit) binary value from a given memory location. 
 - _address_ is a memory location which must be in the range -65535 to 65535. 
 - The return value will be an integer in the range 0 - 255.  
 - An _Illegal Quantity_ error occurs if the argument is out of its respective range.

***Example of PEEK Function:***

  10 PRINT PEEK(13312) AND 15   (Prints the value of screen border color)


_plusBASIC enhancement_

**FORMAT:** PEEK ( @ _page_ , _address_ )

Action: This syntax reads a one-byte (8-bit) binary value from a given memory location in a specified page. 

 - _page_ specifies the RAM page to read from. It is an expression which can be reduced to an 8-bit integer in the range 0 - 63.
 - _address_ is a numeric expression which must be in the range of 0 to 16383.
 - The return value will be an integer in the range 0 - 255.  
 - An _Illegal Quantity_ error occurs if any argument is out of its respective range.

See Also : 
**[DEEK()](BASIC-PEEK-and-DEEK-Functions#deek)**, 
**[PEEK$()](BASIC-PEEK-and-DEEK-Functions#peek-1)**
:warning: peekcolor, peekcolor$, peekscreen, peekscreen$, poke, doke

---

# PEEK$
**TYPE:** [_plusBASIC_ System Function](BASIC-Statement-and-Function-Types)

**FORMAT:** PEEK$ ( _address_ , _length_ )

Action: As above, but reads a series of bytes and returns a string.
 - _address_ is the starting address to read from.
 - _length_ is the number of bytes to read.

***Example of PEEK$ Function:***

` C$=PEEK$($16C,22) `
> Sets C$ to the text "1982 by Microsoft Inc."

_plusBASIC enhancement_

**FORMAT:** PEEK$ ( @ _page , _address_ , _length_ )

Action: As above, but reads a series of bytes from the specified page and returns a string.

See Also : 
**[DEEK()](BASIC-PEEK-and-DEEK-Functions#deek)**, 
**[PEEK()](BASIC-PEEK-and-DEEK-Functions#peek)**
:warning: peekcolor, peekcolor$, peekscreen, peekscreen$, poke, doke

---

# DEEK
**TYPE:** [_plusBASIC_ System Function](BASIC-Statement-and-Function-Types)

**FORMAT:** DEEK ( _address_ )

Action: As above, but reads a two-byte (16-bit) value.
 - The low byte of the returned value is read from _address_ and the high 8 byte is read from _address_ + 1.
 - `PEEKINT(_address_)` is equivalent to 'PEEK(_address_)+256*PEEK(_address_+1)`.

***Example of DEEK Function:***

` A=DEEK(14550) `
> Sets A to the address of BASIC variable table

**FORMAT:** DEEK ( @ _page_ , _address_ )

Action: Same as above, but reads a two-byte (16-bits) binary value from a given memory location in a specified page.

 - The low byte of value is read from the specified address and the high byte is read from the following address.
 - If _address_ is 16383 (the last byte of the page), the high byte is read from address 0 of the following page.
 - An _Overflow_ error occurs on an attempt to read from the last address of pages 20, 21, and 63.
 - An _Illegal_ Quantity error occurs if any argument is out of its respective range.

--- 

# PEEKSCREEN

**TYPE:** [_plusBASIC_ System Function](BASIC-Statement-and-Function-Types)

**FORMAT:** PEEKSCREEN ( _offset_ )

--- 

# PEEKSCREEN$

**TYPE:** [_plusBASIC_ System Function](BASIC-Statement-and-Function-Types)

**FORMAT:** PEEKSCREEN$ ( _offset_ , _length )

# PEEKCOLOR

**TYPE:** [_plusBASIC_ System Function](BASIC-Statement-and-Function-Types)

**FORMAT:** PEEKCOLOR ( _offset_ )

--- 

# PEEKCOLOR$

**TYPE:** [_plusBASIC_ System Function](BASIC-Statement-and-Function-Types)

**FORMAT:** PEEKCOLOR$ ( _offset_ , _length )

