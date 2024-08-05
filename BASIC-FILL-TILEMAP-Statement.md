# FILL TILEMAP

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***
**FORMAT:** FILL TILEMAP ( _startcol_ , _startrow_ ) - ( _endcol_ , _endrow_ ) TILE _tile_ ATTR _attrs_ PALETTE _palette_

**Action:** Fills a rectangular section of the tilemap with the specified tile, attributes and color palette.
  - _startcol_ and _startrow_ specifies the upper-left corner of the rectangle.
  - _endcol_ and _endrow_ specifies the lower-right corner of the rectangle.
  - _tile_ is the index of the tile to fill with.
  - _attrs_ is the tile attributes.
  - _palette_ is the tile palette.
  - Illegal Quantity results from any of the following conditions:
    - _startcol_ or _endcol_ are not in the range 0 through 63.
    - _startrow_ or _endrow_ are not in the range 0 through 31.
    - _endcol_ is less than _startcol_ or _endrow_ is less than _startrow_.
    - _tile_ is not in the range 0 through 511.
    - _attrs_ is not in the range 0 through 255.
    - _palette_ is not in the range 0 through 3.

***
**FORMAT:** FILL TILEMAP TILE _tile_ ATTR _attrs_ PALETTE _palette_

**Action:** As above, but fills entire tilemap.
