# COLORDEF

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** COLORDEF _var$_ = _color_list_

**Action:** Creates a color index list.
 - _var$_ is a simple string variable.
 - color_list is a comma-separated list of color index.
   - Each color index is an integer in the range 0 through 15 corresponding to a palette index.

***Example:***

` COLORDEF C$ = 15 `
> Creates a color index list consisting of color index 15. 
