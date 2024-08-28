# RIGHT$

**TYPE:** [_BASIC_ String Function](BASIC-Statement-and-Function-Types)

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

See Also :  **[LEFT$()](BASIC-LEFT$-Function)**, **[LEN()](BASIC-LEN-Function)**, **[MID$()](BASIC-MID$-Function)**

---
