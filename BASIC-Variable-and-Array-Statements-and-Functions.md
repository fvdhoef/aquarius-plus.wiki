# LEN

**TYPE:** _BASIC_ [Variable Function](BASIC-Statement-and-Function-Types)

**FORMAT:** LEN ( _string_ )

**Action:** Returns the number of characters in the specified string expression. 
 - _string_ is the string expression to be evaluated.
 -  Non-printed characters and blanks are counted.

<details><summary>Examples:</summary>

```
CC$ = "AQUARIUS+ COMPUTER": PRINT LEN(CC$)

  18
```

</details>

***
**FORMAT:** LEN ( * _array_ )

**Action:** Returns the length in bytes of the data portion of the specified array.
 - _array_ is the name of the array to be evaluated.
 - [Undimensioned array error](plusBASIC-Error-Messages) results if the specified array has not been defined using [DIM](#DIM).
 - [Type mismatch error](plusBASIC-Error-Messages) results if the specified array is not numeric.
