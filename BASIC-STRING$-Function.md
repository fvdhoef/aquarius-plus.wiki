# STRING$

**TYPE:** _BASIC_ string repeating function

***

**FORMAT:** STRING$ ( _repeats_, _code_|_string_ )

**Action:** Returns a string that 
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
_plusBASIC enhancement_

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
