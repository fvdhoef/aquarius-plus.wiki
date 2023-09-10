# TILEDEF

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** TILEDEF _var$_ = _pixel_list_

**Action:** Creates a color palette definition list.
 - _var$_ is a simple string variable.
 - pixel_list is a comma-separated list of integer values to be written to the palette indexes
   - Each integer represents two pixels of the tile.
   - The high nybble

***Examples:***

` COLORDEF C$ = $FFF `
> Creates a palette definition list consisting of the single color white. 

` COLOR 1;$000,$00F,$0F0,$0FF,$F00,$F0F,$FF0,$FFF `
> Creates a palette definition list consisting of the colors black, blue, green, cyan, red, magenta, yellow, and white.

` COLOR 0;$000,$111,$222,$333,$444,$555,$666,$777,$888,$999,$AAA,$BBB,$CCC,$DDD,$EEE,$FFF `
> Creates a palette definition list consisting of 16 to shades of gray.
