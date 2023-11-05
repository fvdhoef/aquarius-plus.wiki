# Variable and Arrays

## Floating-point and String Variables

Variables are names that represent data values used in your BASIC statements. 
The value represented by a variable can be assigned by setting it equal to a constant, or it can be the result of calculations in the program. 
Variable data, like constants, can be floating-point numbers, or strings. 

If you refer to a variable name in a program before a value has been assigned, the BASIC Interpreter will automatically create the variable with a value of `0` if it's a floating-point number, or '""' if it's string.

## Variable Names

Variable names can be any length but only the first two characters are considered significant in Aquarius BASIC. 
This means that all names used for variables must NOT have the same first two characters. 

Variable names may NOT be the same as BASIC keywords and they may NOT contain keywords in  the middle of variable names. 
Keywords include all BASIC commands, statements, function names and logical operator names. 
A **Syntax error** will result if you accidentally use a keyword in the middle of a variable name.

The characters used to form variable names are the alphabet and the numbers 0-9. The first character of the name must be a letter. 
A dollar sign `$` at the end of a variable name declares a string variable, otherwise the variable type is floating-point. 

***Examples:***
 - Legal variable names
   + `A$="GROSS SALES"`
   + `MTH$="JAN"+A$`
   + `FP=12.5     `
   + `SUM=FP*CNT% `
 - Illegal variable names
   + `FORT`
   + `BAND`
  
### _plusBASIC enhancement_

A one or two character variable name may be followed with a tilde `~` followed by a series of letters, digits or tildes (and optional `$`).
This series can include keywords, so space is required between a numeric tilde variable and following `AND` or `OR` operator.
