# ABS

**TYPE:** _BASIC_ conversion function

***

**FORMAT:** ABS ( _expr_ )

**Action:** Returns a the absolute value of the numeric expression _expr_
  - _expr_ is the numeric expression to be evaluated

***Examples:***

` PRINT ASC("Z") `
> Prints `90` (the ASCII value of "Z")

` X = ASC("zebra") `
> Sets X to 122 (the ASCII value of "z")

` J = ASC(J$) `
> Sets J to the ASCII value of the first character of J$

***

# ASC$

**TYPE:** _plusBASIC_ string function

***

**FORMAT:** ASC$ ( _hexstring_ )

**Action:** Converts a hexadecimal string to a binary string.
  - _hexstring_ is a string containing an even number of hexadecimal digits.
    - Returns a string of length 0 if the length of _hexstring_ is 0.
    - Illegal Quantity results if _hexstring_ contains an off number of characters or if any characters are not hexadecimal digits.

***Examples:***

` PRINT ASC("30313233") `
> Prints `0123`

``` 
10 READ H$ 
20 A$=ASC$(H$)
30 DATA FF
```
> Sets A$ to a ASCII character 255.
