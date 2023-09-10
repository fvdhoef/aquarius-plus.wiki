# COLOR

**TYPE:** _plusBASIC_ graphics statement

***
***NOTE: This syntax has been deprecated and will not be available in the next release. See SETCOLOR statement for new syntax.***

**FORMAT:** COLOR *palette* ; *rgb_list*

**Action:** Sets one or more palette entries to the specified colors.
 - *palette* is the palette to modify (0 through 3).
   - Screen 0 (text) always uses palette 0.
   - Screen 1 (bitmap) always uses palette 1.
   - `Illegal quantity` results if *palette* is not between 0 and 3.
 - *rgb_list* is a comma-separated list of integer values to be written to the palette indexes
   - Each integer represents an RGB color with blue in bits 0-3, green in bits 4-7, and red in bits 8-11.
   - An RGB color can be represented as a hexadecimal constant in the form `$rgb`, with each digit being the intensity of the respective component 

***Examples:***

` COLOR 0;$FFF `
> Sets the first index of palette 0 to white, changing text screen color 0 from black to white.

` COLOR 0;0 `
> Sets the first index of palette 0 to black, changing text screen color 0 back to black.

` COLOR 1;$000,$00F,$0F0,$0FF,$F00,$F0F,$FF0,$FFF `
> Sets the first eight bitmap colors to black, blue, green, cyan, red, magenta, yellow, and white.

` COLOR 0;$000,$111,$222,$333,$444,$555,$666,$777,$888,$999,$AAA,$BBB,$CCC,$DDD,$EEE,$FFF `
> Sets the text screen colors to shades of gray.

***
***NOTE: This syntax has been deprecated and will not be available in the next release. See SETCOLOR statement for new syntax.***

**FORMAT:** COLOR *palette* , *index* ; *rgb_list*

**Action:** As above, but entries are set starting at the specified index.
***Examples:***

` COLOR 0,6;$FFF `
> Sets color entry 6 of palette 0 to white, changing text color 6 from cyan to white.

` COLOR 1,8;$000,$00F,$0F0,$0FF,$F00,$F0F,$FF0,$FFF `
> Sets the last eight bitmap colors to black, blue, green, cyan, red, magenta, yellow, and white.

***


` COLOR 0;0 `
> Sets the first index of palette 0 to black, changing text screen color 0 back to black.

` COLOR 1;$000,$00F,$0F0,$0FF,$F00,$F0F,$FF0,$FFF `
> Sets the first eight bitmap colors to black, blue, green, cyan, red, magenta, yellow, and white.

` COLOR 0;$000,$111,$222,$333,$444,$555,$666,$777,$888,$999,$AAA,$BBB,$CCC,$DDD,$EEE,$FFF `
> Sets the text screen colors to shades of gray.

