# HEX$

**TYPE:** [_USB BASIC_ string function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** HEX$ ( _number_ )

**Action:** Returns string containing *number* in two-byte hexadecimal format.
  - _number_ is an expression that reduces to in integer in the range -32768 to 32767.

***Examples:***

` PRINT HEX$(1) `
> Prints "01"

` 10 PRINT HEX$(PEEK(12288)) `
> Prints the HEX value of the border char (usually "20", SPACE character)

***
_plusBASIC enhancement_

**TYPE:** [_plusBASIC_ string function](BASIC-Statement-and-Function-Types)

 - _address_ can be in the range -65535 and 65535 ($0000 to $FFFF).

**FORMAT:** HEX$ ( _string_ )

**Action:** Returns string containing a list of two-character hexadecimal numbers corresponding to the characters in _string_.
  - _string_ is an expression that evaluates to a string no more than 127 characters long.
  - The returned string will be twice as long as the argument string.

***Examples:***

` PRINT HEX$("ABC") `
> Prints ` 414243 `

` 10 PRINT HEX$(STR$(10)) `
> Prints ` 203132 `

