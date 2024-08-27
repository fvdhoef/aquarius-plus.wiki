# VAL

**TYPE:** [BASIC Numeric Function](BASIC-Statement-and-Function-Types)

**FORMAT:** VAL(_string_)

**Action:** 

Returns a numeric value representing the data in the _string_ argument. If the first non-blank character of the string is not a plus sign (+), minus sign (-), or a digit the value returned is zero. String conversion is finished when the end of the string or any non-numeric character is found (except decimal point or exponential e).


_EXAMPLE of VAL Function:_

```
10 INPUT#1, NAM$, ZIP$
20 IF VAL(ZIP$) < 19400 OR VAL(ZIP$) > 96699 THEN PRINT NAM$ TAB(25) "GREATER PHILADELPHIA"
```


---
