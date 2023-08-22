# POKE

**TYPE:** System Statement

***

**FORMAT:** POKE _address_ , _value_

**Action:** The POKE statement is used to write a one-byte (8-bits) binary value into a given memory location. 
 - _location_ is an expression which can be reduced to an integer in the range of -65535 to 65535. 
 - _value_ is an expression which can be reduced to an integer in the range 0 to 255. 
 - An _?Illegal Quantity_ error occurs if either argument is out of its respective range.

***Examples of POKE Statement:***

` POKE 12329,65 `
> Puts an "A" at position 1 on the screen.
` POKE 36879,8 `
> Puts 8 into memory locations 36879

***

## _Coming soon:_

**FORMAT:** POKE! _address_ , _value_

**Action:** Same as above, but writes a two-byte (16-bits) binary value.
 - _value_ is an expression which can be reduced to an integer in the range -65535 to 65535.    
   - The low byte of _value_ is written to the specified address and the high byte is written to the following address.
 - An _?Illegal Quantity_ error occurs if either argument is out of its respective range.

***

**FORMAT:** POKE @ _page_ , _address_, _value_

**Action:** This syntax writes a one-byte (8-bits) binary value into a given memory location in a specified page . 
 - The _page_ specifies the RAM page to write to. It is an expression which can be reduced to an 8-bit integer. The allowed pages are:
   * 20 for Video RAM
   * 21 for Character RAM
   * 32 to 63 for main RAM
 - The _location_ is a numeric expression which must be in the range of 0 to 16383. 
 - The _value_ is an expression which can be reduced to an integer value of 0 to 255. 
 - An _?Illegal Quantity_ error occurs if any argument is out of its respective range.

***

**FORMAT:** POKE! @ _page_ , _address_, _value_

**Action:** Same as above, but writes a two-byte (16-bits) binary value.
 - _value_ is an expression which can be reduced to an integer in the range -65535 to 65535.    
   - The low byte of _value_ is written to the specified address and the high byte is written to the following address.
   - If _location_ is 16383 (the last byte of the page), the high byte is written to address 0 of the following page. 
     - An _?Overflow_ error occurs on an attempt to write to the last byte of pages 20, 21, and 63.
 - An _?Illegal Quantity_ error occurs if any argument is out of its respective range.

