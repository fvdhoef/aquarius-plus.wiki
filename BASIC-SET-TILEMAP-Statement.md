# SET TILEMAP

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** SET TILEMAP OFFSET _x-offset_ , _y-offset_ 

**Action:** Sets the tilemap offset.
 - _x-offset_ is in integer in the range 0 through 511.
 - _y-offset_ is in integer in the range 0 through 255.

***Examples:***

` SET TILEMAP OFFSET 20, 10 `
> Sets the tile map x-offset to 20 and y-offset to 10.

***

**FORMAT:** SET TILEMAP (_x_,_y_) TO TILE _tile#_ ATTR _attrs_ PALETTE _palette#_

**Action:** Sets the tile to be displayed in a tilemap cell.
 - _x_ is in integer in the range 0 through 63 which specifies the cell column.
 - _y_ is in integer in the range 0 through 31 which specified the cell row.
 - _tile#_ is the index of the tile to display.
 - _attrs_ is the display attributes.
 - _palette#_ is defines which palette to use.

***Examples:***

` SET TILEMAP (_x_,_y_) TO _int_ `
> Sets the cell at row 1 and column 2 of the tilemap to display display a tile using a combined tile index and properties.
 - _x_ is in integer in the range 0 through 63 which specifies the cell column.
 - _y_ is in integer in the range 0 through 31 which specified the cell row.
 - _int_ is an integer that defines both the tile index and it's properties.
