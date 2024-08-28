# STR$

**TYPE:** [_BASIC_ String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** STR$(_numeric_)

**Action:** 

`STR$` gives you the string representation of the numeric value of the argument. When the `STR$` value is converted to each variable
represented in the _numeric_ argument, any number shown is followed by a space and, if it's positive, it is also preceded by a space.


_EXAMPLES of STR$ Function:_

```
100 FLT = 1.5E4: ALPHA$ = STR$(FLT)
110 PRINT FLT, ALPHA$

15000     15000
```

---
