# GETCOLOR$

**TYPE:** [_plusBASIC_ graphics function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** GETTILE$ ( _tile_ )

**Action:** Returns the pixel date of the specified tile.
  - _tile_ is a tile number in the range 0 through 155.
  - Returns a 32 character binary string containing the tile pixels.

***Examples:***

` T$ = GETCOLOR$(13) `
> Populates string variable T$ with the pixel data from tile 13.
