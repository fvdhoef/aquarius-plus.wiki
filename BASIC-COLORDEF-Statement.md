# COLORDEF

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** COLORDEF _var$_ = _rgb_list_

**Action:** Creates a color palette definition list.
 - _var$_ is a simple string variable.
 - rgb_list is a comma-separated list of integer values to be written to the palette indexes
   - Each integer represents an RGB color with blue in bits 0-3, green in bits 4-7, and red in bits 8-11.
   = An RGB color can be represented as a hexadecimal constant in the form $rgb, with each digit being the intensity of the respective component

***Examples:***

` COLORDEF C$ = $FFF `
> Creates a palette definition list consisting of the single color white. 

` COLOR 1;$000,$00F,$0F0,$0FF,$F00,$F0F,$FF0,$FFF `
> Creates a palette definition list consisting of the colors black, blue, green, cyan, red, magenta, yellow, and white.

` COLOR 0;$000,$111,$222,$333,$444,$555,$666,$777,$888,$999,$AAA,$BBB,$CCC,$DDD,$EEE,$FFF `
> Creates a palette definition list consisting of 16 to shades of gray.
