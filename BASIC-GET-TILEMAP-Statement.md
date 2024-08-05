# GET TILEMAP

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***
**FORMAT:** GET TILEMAP ( _startcol_ , _startrow_ ) - ( _endcol_ , _endrow_ ) , *_arrayname_

**Action:** Copies a rectangle section of cells from the tilemap to a numeric array.
  - _startcol_ and _startrow_ specifies the upper-left corner of the rectangle.
  - _endcol_ and _endrow_ specifies the lower-right corner of the rectangle.
  - _arrayname_ is the name of the array to copy the tilemap data into.
    - The array must already be DIMensioned to a size large enough to hold the data.
    - To calculate the size of an array needed to store the elements in a rectangle:
      - Multiply the width of the rectangle in columns by the height in lines.
      - Round up to an even number
      - Divide by two
  - Illegal Quantity results from any of the following conditions:
    - _startcol_ or _endcol_ are not in the range 0 through 63.
    - _startrow_ or _endrow_ are not in the range 0 through 31.
    - _endcol_ is less than _startcol_ or _endrow_ is less than _startrow_.

***Examples:***
```
10 DIM A(13)
20 GET TILEMAP (2,3)-(7,8),*A
```
> Copies tilemap contents from column 2, line 3 to column 7, line 8 into array A().

***
**FORMAT:** GET TILEMAP ( _startcol_ , _startrow_ ) - ( _endcol_ , _endrow_ ) , ^_stringvar_

**Action:** As above but copies the tilemap cells to string variable.
  - _stringvar_ is the name of the array to copy the tilemap data into.
    - The total number of cells in the rectangle must be less than 127.
  - `String too long error` results if the rectangle contains more than 126 cells.

***Examples:***
```
10 DIM A(13)
20 GET TILEMAP (2,3)-(7,8),^A$(1)
```
> Copies text tilemap contents from column 2, line 3 to column 7, line 8 into string variable A$(1).
