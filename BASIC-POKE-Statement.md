# POKE

**TYPE:** System Statement

**FORMAT:** POKE _address_ , _value_

**Action:** The POKE statement is used to write a one-byte (8-bits) binary value into a given memory location. 
 - The _location_ is an expression which must equal a value in the range of -65535 to 65535. 
 - The _value_ is an expression which can be reduced to an integer value of 0 to 255. 
 - If either argument is out of its respective range, the BASIC error message ?ILLEGAL QUANTITY occurs.

### Examples of POKE Statement:

` POKE 12329,65 `
> Puts an "A" at position 1 on the screen.
` POKE 36879,8 `
> Puts 8 into memory locations 36879

## _Coming soon:_

**FORMAT:** POKE! _address_ , _value_

**Action:** Same as above, but writes a two-byte (16-bits) binary value.
 - The _value_ is an expression which can be reduced to an integer value of -65535 to 65535. 
   - The low byte of _value_ is written to the specified address and the high byte is written to the following address.
 - If either argument is out of its respective range, the BASIC error message ?ILLEGAL QUANTITY occurs.

**FORMAT:** POKE @page, _address_, _value_

**Action:** This syntax writes a one-byte (8-bits) binary value into a given memory location in a specified page . 
 - The _page_ specifies the RAM page to write to. The allowed values are:
   * 
The _location_ is an arithmetic expression which must equal a value in the range of -65535 to 65535. The _value_ is an expression which can be reduced to an integer value of 0 to 255. If either value is out of its respective range, the BASIC error message ?ILLEGAL QUANTITY occurs.

