# DEF TILELIST

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** DEF TILELIST _var$_ = _tile_list_

**Action:** Creates a color index list.
 - _var$_ is a string variable or string array element.
 - tile_list is a comma-separated list of tile indexes in the range 0 through 511.

***Example:***

` DEF TILELIST A$ = 13, 13, 14 `
> Creates a tile list consisting of tile indexes 13, 13, and 14.
