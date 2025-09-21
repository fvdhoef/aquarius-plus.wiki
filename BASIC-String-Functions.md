# LEFT$

**TYPE:** _BASIC_ [String Function

**FORMAT:** LEFT$(_string_,_integer_)

**Action:** Returns a string comprised of the leftmost _integer_ characters of the _string_. The integer argument value must be in the range 0 to 255. If the integer is greater than the length of the string, the entire string will be returned. If an _integer_ value of zero is used,
then a null string (of zero length) is returned.

<details><summary>Examples:</summary>

```
  10 A$ = "AQUARIUS COMPUTERS"
  20 B$ = LEFT$(A$,8): PRINT B$
  RUN

  AQUARIUS
```

</details>

*** 

# MID$

**TYPE:** _BASIC_ [String Function

**FORMAT:** MID$(_string_,_numeric-1_[,_numeric-2_])

**Action:** 

The MID$ function returns a sub-string which is taken from within a larger _string_ argument. The starting position of the sub-string is defined by the _numeric-1_ argument and the length of the sub-string by the _numeric-2_ argument. Both of the numeric arguments can have values ranging from 0 to 255.

If the _numeric-1_ value is greater than the length of the _string_, or if the _numeric-2_ value is zero, then MID$ gives a null string value.  If the _numeric-2_ argument is left out, then the _BASIC_ will assume that a length of the rest of the string is to be used.  If the source string has fewer characters than _numeric-2_, from the starting position to the end of the string argument, then the whole rest of the string is used.

_EXAMPLE of MID$ Function:_

```
10 A$="GOOD"
20 B$="MORNING EVENING AFTERNOON"
30 PRINT A$ + MID$(B$,8,8)

GOOD EVENING
```

***

# RIGHT$

**TYPE:** _BASIC_ [String Function

**FORMAT:** RIGHT$(_string_,_numeric_)

**Action:** 
The RIGHT$ function returns a sub-string taken from the right-most end of the _string_ argument.  The length of the sub-string is defined by the _numeric_ argument which can be any integer in the range of 0 to 255.  If the value of the numeric expression is zero, then a null string ("") is returned.  If the value you give in the _numeric_ argument is greater than the length of the _string_ then the entire string is returned.

_EXAMPLES of RIGHT$ Function:_

```
10 MSG$="Aquarius+ Computer"
20 PRINT RIGHT$(MSG$,8)
RUN

Computer
```

***
# TRIM$

**TYPE:** plusBASIC _v0.21x_ [String Function

**FORMAT:** TRIM$ ( _string_ )

**Action:** Trims white space characters from both ends of string.
 - _string_ is the string to be trimmed.
 - Whitespace characters are characters with an ASCII value less than or equal to 32 (Space).

<details><summary>Examples:</summary>

```
TRIM$("   123   ")
```
> Returns string `123`


```
TRIM$("      ")
```
> Returns string with length 0.

</details>

**FORMAT:** TRIM$(_string_,_chars_)

**Action:** As above, but trims the specified characters from each end of the string.
 - _chars_ is a string containing a list of characters to be trimmed.

<details><summary>Examples:</summary>

```
TRIM$("@@@123@@@","@") 
```
> Returns string `123`.

```
TRIM$("@@@@@@","@") 
```
> Returns string with length 0.

```
TRIM$("#*#abc#*#","*#")
```
> Returns string `abc`.

</details>

***
# TRIML$

**TYPE:** plusBASIC _v0.21x_ [String Function

**FORMAT:** TRIML$ ( _string_ )

**Action:**  As above but trims whitespace characters from the left end of the string.

<details><summary>Examples:</summary>

```
PRINT TRIML$("   123   ");"x" `
```
> Returns string `123   `.

```
TRIML$("      ")
```
> Returns string with length 0.

</details>

**FORMAT:** TRIML$(_string_,_chars_)

**Action:** As above, but trims the specified characters from the left end of the string.

<details><summary>Examples:</summary>

```
TRIML$("@@@123@@@","@") 
```
> Returns string `123@@@`.

```
TRIML$("@@@@@@","@")
```
> Returns string with length 0.

```
TRIML$("#*#abc#*#","*#")
```
> Returns string `abc#*#`.

</details>

***
# TRIMR$

**TYPE:** plusBASIC _v0.21x_ [String Function

**FORMAT:** TRIMR$ ( _string_ )

**Action:**  As above but trims whitespace characters from the left end of the string.

<details><summary>Examples:</summary>

```
TRIMR$("   123   ")
```
> Returns string `   123`.

```
TRIMR$("      ")
```
> Returns string with length 0.

</details>

**FORMAT:** TRIMR$(_string_,_chars_)

**Action:** As above, but trims the specified characters from the left end of the string.

<details><summary>Examples:</summary>

```
 TRIMR$("@@@123@@@","@")
```
> Returns string `@@@123`.

```
TRIMR$("@@@@@@","@")
```
> Returns string with length 0.

`''
TRIMR$("#*#abc#*#","*#")
'''
> Returns string `#*#abc`.

</details>

***
# STRING$

**TYPE:** _plusBASIC_ string function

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
