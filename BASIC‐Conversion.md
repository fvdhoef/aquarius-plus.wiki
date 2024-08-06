# ARGS

**TYPE:** [_plusBASIC_ conversion function](BASIC-Statement-and-Function-Types)

**FORMAT:** ARGS

**Action:** Returns the	number of arguments to the RUN statement.

***Examples:***

***

# ASC

**TYPE:** [_BASIC_ conversion function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** ASC ( _string_ )

**Action:** Returns a number from 0 to 255 which corresponding to the ASCII value of the first character in the string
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
