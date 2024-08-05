# STRING$

**TYPE:** [_plusBASIC_ string function](BASIC-Statement-and-Function-Types)

**FORMAT:** STRING$ ( _length_ )

Action: Returns a string of composed of _length_ spaces (ASCII code 32).
 - _length _ is an expression that evaluates to an integer.
 - Illegal Quantity Error results if _length_ is not in the range 0 through 255.

***Example:***

` PRINT "<";STRING$(20);">" `
> Prints `<                    >`

***

**FORMAT:** STRING$ ( _length_ , _byte_ )
Action: As above, but the string is composed of the characters with ASCII code _byte_.
 - _byte _ is an expression that evaluates to an integer.
 - Illegal Quantity Error results if _byte_ is not in the range 0 through 255.

***Example:***

` PRINT STRING$(5,64) `
> Prints `@@@@@`

` PRINT STRING$(3,'Z') `
> Prints `ZZZ`

***

**FORMAT:** STRING$ ( _length_ , _string_ )

Action: As above, but the string is composed of the first character of _string_.
 - Illegal Quantity Error results if _string_ is empty.

***Example:***
```
  10 X$=STRING$(10,"-")
  20 PRINT X$;"MONTHLY REPORT";X$
```
Prints ` ----------MONTHLY REPORT---------- `
