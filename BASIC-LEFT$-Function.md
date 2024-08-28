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

See Also : **[LEN()](BASIC-LEN-Function)**, **[MID$()](BASIC-MID$-Function)**, **[RIGHT$()](BASIC-RIGHT$-Function)**

---
