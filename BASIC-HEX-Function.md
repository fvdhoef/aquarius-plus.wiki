# HEX

**TYPE:** _USB BASIC_ string function

***

**FORMAT:** HEX$ ( _number_ )

**Action:** Returns string containing *number* in two-byte hexadecimal format.
  - _number_ is an expression that reduces to in integer in the range -32768 to 32767.

***Examples of HEX$:***

` PRINT HEX$(1) `
> Prints "01"

` 10 PRINT HEX$(PEEK(12288)) `
> Prints the HEX value of the border char (usually "20", SPACE character)

***
_plusBASIC enhancement_

 - _address_ can be in the range -65535 and 65535 ($0000 to $FFFF).
