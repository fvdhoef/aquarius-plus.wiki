# DEF TILELIST

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** DEF TILELIST _var$_ = _tile_list_

**Action:** Creates a color index list.
 - _var$_ is a simple string variable.
 - tile_list is a comma-separated list of tile numbers in the range 0 through 511.
   - Each attribute values is calculated by adding the following numbers for each attribute to be set:

***Example:***

` DEF TILELIST A$ = 13, 13, 14 `
> Creates a tile list consisting of tile numbers 13, 13, and 14.
