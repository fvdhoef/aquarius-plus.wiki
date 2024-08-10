# FRE

**TYPE:** [_BASIC_ Function](BASIC-Statement-and-Function-Types)

**FORMAT:** FRE ( _number_ )

**Action:** 

This function tells you how much RAM is available for your program 
and its variables. If a program tries to use more space than is
available, the [Out of memory error](plusBASIC-Error-Messages) results.

The expression in parentheses can have any value, and it is not used in
the calculation.

:warning: NOTE: If the result of FRE is negative, add 65536 to the FRE number to 
get the number of bytes available in memory. 

:thought_balloon: 

Aquarius<sup>+</sup> : This is the memory available and visible to _plusBASIC_ and does not include memory beyond the 64k address space boundary.

The following always tells you the current available RAM:
  
```
PRINT FRE(0) - (FRE(0) < 0)* 65536
```

***EXAMPLES of FRE Function:***

```
PRINT FRE(0)
10 X = (FRE(K)-1000)/7
950 IF FRE(0)< 100 THEN PRINT "NOT ENOUGH ROOM"
```

---