# CLEAR

**TYPE:** [BASIC memory statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** CLEAR

**Action:** Clears BASIC workspace.
  - All simple variable and array definitions are discarded, freeing the variable space.
  - The machine stack is reset, clearing all FOR loops and active GOSUBs.
  - All string string refences are discarding, freeing string space.
  - ON ERROR error traps are cleared and ERR and ERRLINE are set to 0. 
  - The BASIC program is preserved.

**FORMAT:** CLEAR _integer_

**Action:** As above but sets the amount of string space.
  - _integer_ is the new size of string space bytes.
  - The default string space size is 1024 bytes.

**FORMAT:** CLEAR _integer_ , _address_

**Action:** As above but sets the top of BASIC memory
  - The end of BASIC memory is set to 1 less than _address_.
  - The default top of memory is address 49152.

***
_plusBASIC v0.22v enhancement_

**TYPE:** [plusBASIC system statement](BASIC-Statement-and-Function-Types)


**FORMAT:** CLEAR _array_list_

**Action:** Clears the data in the specified array(s)
  - _array_list_ is one or more array reference in the form *_var_ or *_var_$ seperated by commas.
  - All the bytes in the array data are set to 0, setting all elements of a numeric array to 0, and all elements of a string array to "".
  - A garbge collection is done when a string array is specfied.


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
