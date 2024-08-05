# PUT SCREEN

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***
**FORMAT:** PUT SCREEN ( _column_ , _row_ ) , _arrayname_

**Action:** Copies a rectangle of text screen data from a numeric array to the screen.
  - _column_ and _row_ specifies the screen position of the upper-left corner of the rectangle.
  - _endcol_ and _endrow_ specifies the lower-right corner of the rectangle.
  - _arrayname_ is the name of the array to copy the screen data from.
  - The width and height of the rectangle is defined when the array is populated with a GET statement.
  - Illegal Quantity results from any of the following conditions:
    - _column_ is not in the range 0 through 39.
    - _row_ is not in the range 0 through 24.

***Examples:***
```
10 DIM A(13)
20 GET SCREEN (2,3)-(7,8),*A
30 PUT SCREEN (10,5),*A
```
> Copies text screen contents from column 2, line 3 through column 7, line 8 to column 10, line 5 through column 15, line 10.
