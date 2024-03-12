# STRING$

**TYPE:** _BASIC_ string repeating function

**FORMAT:**
 - STRING$ (*length*)
   - Action: Returns a string of *length* whose characters all spaces (ASCII code 32).
 - STRING$ (*length*, *byte* )
   - Action: Returns a string of *length* whose characters all have ASCII code *byte*.
 - STRING$ (*length*, *string* )
   - Action: Returns a string of *length* whose characters are all r the first character of *string*.
**Action:** Returns a string that 
  - _string_ is the string to be evaluated.
  - Illegal quantity results if the length of _string_ is zero.

***Example:***
```
  10 X$ = STRING$ (10 , 45)
  20 PRINT X$ "MONTHLY REPORT" X$
```
Prints ` ----------MONTHLY REPORT---------- `