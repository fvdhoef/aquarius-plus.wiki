# PUT TILEMAP

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***
**FORMAT:** PUT TILEMAP ( _column_ , _row_ ) , *_arrayname_

**Action:** Copies a rectangle of tilemap data from a numeric array to the screen.
  - _column_ and _row_ specifies the screen position of the upper-left corner of the rectangle.
  - _arrayname_ is the name of the array to copy the screen data from.
  - The width and height of the rectangle is defined when the array is populated with a GET TILEMAP statement.
  - Illegal Quantity results from any of the following conditions:
    - _column_ is not in the range 0 through 63.
    - _row_ is not in the range 0 through 31.

***Examples:***
```
10 DIM A(13)
20 GET TILEMAP (2,3)-(7,8),*A
30 PUT TILEMAP (10,5),*A
```
> Copies tilemap contents from column 2, line 3 through column 7, line 8 to column 10, line 5 through column 15, line 10.

***
**FORMAT:** PUT TILEMAP ( _column_ , _row_ ) , ^_stringvar_

**Action:** As above but copies the tilemap cells to string variable.
  - _column_ and _row_ specifies the screen position of the upper-left corner of the rectangle.
  - _stringvar_ is the name of the array to copy the tilemap data into.

***Examples:***
```
10 DIM A(13)
20 GET TILEMAP (2,3)-(7,8),^A$(1)
30 PUT TILEMAP (10,5),^A$(1)
```
> Copies text tilemap contents from column 2, line 3 to column 7, line 8 into string variable A$(1) to column 10, line 5 through column 15, line 10. 

