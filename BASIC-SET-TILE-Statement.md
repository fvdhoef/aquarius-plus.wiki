# SET TILE

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** SET TILE _tile_ TO _tiledata_

**Action:** Populates the pixels in a tile.
 - _tile_ is the tile number in the range 0 through 511.
 - _tiledata_ is string containing the binary pixel color indexes

***Examples:***

` SET TILE 7 TO $"FFFFFFFFF0000000FF0000000FF0000000FF0000000FF0000000FF0000000FFFFFFFFF" `
> Sets tile 7 to an unfilled square with color index 15.
