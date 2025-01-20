# LEFT$

**TYPE:** [_BASIC_ String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** LEFT$(_string_,_integer_)

**Action:** 
Returns a string comprised of the leftmost _integer_ characters of the _string_. The integer argument value must be in the range 0 to 255. If the integer is greater than the length of the string, the entire string will be returned. If an _integer_ value of zero is used,
then a null string (of zero length) is returned.


_EXAMPLES of LEFT$ Function:_

```
  10 A$ = "AQUARIUS COMPUTERS"
  20 B$ = LEFT$(A$,8): PRINT B$
  RUN

  AQUARIUS
```

*** 

# MID$

**TYPE:** [_BASIC_ String Function](BASIC-Statement-and-Function-Types)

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

---
