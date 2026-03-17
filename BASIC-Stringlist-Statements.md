# DEF BYTELIST

**TYPE:** _plusBASIC_ string statement

**FORMAT:** DEF BYTELIST _var$_ = _byte_list_

**Action:** Creates a string list of 8-bit numbers.
 - _var$_ is a simple string variable.
  - _byte_list_ is a series of numeric expressions separated by commas.
  - Each number will be stored as one character, making the resulting string length the same as that of the list.
  - Error 5, `Illegal Quantity` results if number is not in the range -256 through 255.
  - Numbers less than 0 are treated as twos-complement, resulting in binary value of 256 + number.

***
# APPEND BYTELIST

**TYPE:** _plusBASIC v0.27i_ string statement

**FORMAT:** APPEND BYTELIST _var$_ = _byte_list_

**Action:** As `DEF BYTELIST` but appends to the end of the string list.

***
# DEF INTLIST

**TYPE:** _plusBASIC_ system statement_t

**FORMAT:** DEF INTLIST _var$_ = _integer_list_

**Action:** Creates a binary string of two byte integers in LSB, MSB order,.
 - _var$_ is a simple string variable.
  - _integer_list_ is a series of numeric expressions separated by commas
  - The length of the string will be the number of integers times 2.
  - Numbers less than 0 are treated as twos-complement, resulting in binary value of 65536 + number.

<details><summary>Examples</summary>

```
DEF INTLIST A$ = -1, 1, 32768
```
> Creates a binary string consisting of the integers 65535, 1, 32768.

</details>

***
# APPEND INTLIST

**TYPE:** _plusBASIC v0.27i_ string statement

**FORMAT:** APPEND INTLIST _var$_ = _byte_list_

**Action:** As `DEF INTLIST` but appends to the end of the string list.

***
# DEF RECTLIST

**TYPE:** _plusBASIC v0.71h_ string statement

**FORMAT:** DEF RECTLIST _var$_ = _rectangle_list_

**Action:** Creates a binary string containing a series rectangle coordinates.
 - _var$_ is a simple string variable.
 - _rectangle_list_ is a series coordinate sets separated by semicolons.
   - Each coordinate set has the syntax _x1_ , _y1_ , _x2_ , _y2_.
 - The length of the string will be the number of coordinate sets times 8.

<details><summary>Examples</summary>

```
DEF RECTLIST R$ = 5,7,10,11;20,30,40,50
```
> Creates a binary string consisting of two rectangles.

</details>

***
# APPEND RECTLIST

**TYPE:** _plusBASIC v0.71h_ string statement

**FORMAT:** APPEND RECTLIST _var$_ = _rectangle_list_

**Action:** As above but appends to the end of the string list.
