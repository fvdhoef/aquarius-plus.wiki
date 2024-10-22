**# DEPRECATED**

# ASC

**TYPE:** [_BASIC_ Numeric Function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** ASC ( _string_ )

**Action:** Returns a number from 0 to 255 which corresponding to the ASCII value of the first character in the string.
  - _string_ is the string to be evaluated.
  - Illegal quantity results if the length of _string_ is zero.

***Examples:***

` PRINT ASC("Z") `
> Prints `90` (the ASCII value of "Z")

` X = ASC("zebra") `
> Sets X to 122 (the ASCII value of "z")

` J = ASC(J$) `
> Sets J to the ASCII value of the first character of J$

***
_plusBASIC v0.23h enhancement_

**FORMAT:** ASC ( _string_ , _pos_ )

**Action:** Returns a number from 0 to 255 which corresponding to the ASCII value of the specified character in the string.
  - _string_ is the string to be evaluated.
  - _pos_ is the position of the character.
  - Illegal quantity results if _pos_ is less than one or greater than the length of _string_.

***Examples:***

` PRINT ASC("ABCDE",3) `
> Prints `67` (the ASCII value of "C")
