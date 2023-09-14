# SETCOLOR

***Coming soon!***

**TYPE:** _plusBASIC_ graphics statement

***
**FORMAT:** SETCOLOR *palette* TO *rgb_values*

**Action:** Sets one or more palette entries to the specified colors.
 - *palette* is the palette to modify (0 through 3).
   - Screen 0 (text) always uses palette 0.
   - Screen 1 (bitmap) always uses palette 1.
   - `Illegal quantity` results if *palette* is not between 0 and 3.
 - *rgb_values* is a comma-separated list of integer values to be written to the palette indexes
   - Each integer represents an RGB color with blue in bits 0-3, green in bits 4-7, and red in bits 8-11.
   - An RGB color can be represented as a hexadecimal constant in the form `$rgb`, with each digit being the intensity of the respective component 

***Examples:***

` SET COLOR 0 TO $FFF `
> Sets the first index of palette 0 to white, changing text screen color 0 from black to white.

` SET COLOR 0 TO 0 `
> Sets the first index of palette 0 to black, changing text screen color 0 back to black.

` SET COLOR 1 TO $000,$00F,$0F0,$0FF,$F00,$F0F,$FF0,$FFF `
> Sets the first eight bitmap colors to black, blue, green, cyan, red, magenta, yellow, and white.

` SET COLOR 0 TO $000,$111,$222,$333,$444,$555,$666,$777,$888,$999,$AAA,$BBB,$CCC,$DDD,$EEE,$FFF `
> Sets the text screen colors to shades of gray.

***

**FORMAT:** SETCOLOR *palette* , *index* TO *rgb_values*

**Action:** As above, but entries are set starting at the specified index.

***Examples:***
` SET COLOR 0,6 TO $FFF `
> Sets color entry 6 of palette 0 to white, changing text color 6 from cyan to white.

` SET COLOR 1,8 TO $000,$00F,$0F0,$0FF,$F00,$F0F,$FF0,$FFF `
> Sets the last eight bitmap colors to black, blue, green, cyan, red, magenta, yellow, and white.

***

**FORMAT:** SETCOLOR *palette* TO *rgblist*

**FORMAT:** SETCOLOR *palette* , *index* TO *rgblist*

**Action:** As above, but the entries are passed in a string.
- *rgblist* is a string of two byte palette entries.
- An *rgblist* be created using the **DEF INTLIST** statement.

***Examples:***
``` 
DEF INTLIST G$=$000,$010,$020,$030,$040,$050,$060,$070,$080,$090,$0A0,$0B0,$0C0,$0D0,$0E0,$0F0 
SET COLOR 0 TO G$
```
> Sets the text screen colors to shades of gray.
