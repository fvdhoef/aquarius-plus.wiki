# SET PALETTE

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***
**FORMAT:** SET PALETTE *palette* TO *rgb_list*

**Action:** Sets one or more palette entries to the specified colors.
 - *palette* is the palette to modify (0 through 3).
   - Screen 0 (text) always uses palette 0.
   - Screen 1 (bitmap) always uses palette 1.
   - `Illegal quantity` results if *palette* is not between 0 and 3.
 - *rgb_list* is a string of RGB values created with the `DEF RGBLIST` statement.

***Examples:***

```
DEF RGBLIST W$ = 15,15,15
SET PALETTE 0 TO W$ 
```
> Sets the first index of palette 0 to white, changing text screen color 0 from black to white.

```
DEF RGBLIST B$ = 0,0,0
SET PALETTE 0 TO B$ 
```
> Sets the first index of palette 0 to black, changing text screen color 0 back to black.

```
DEF RGBLIST P$ = 0,0,0; 0,0,$F; 0,$F,0; 0,$F,$F; $F,0,0; $F,0,$F; $F,$F,0; $F,$F,$F
SET PALETTE 1 TO P$ 
```
> Sets the first eight bitmap colors to black, blue, green, cyan, red, magenta, yellow, and white.

```
DEF RGBLIST G$ = 0,0,0; 1,1,1; 2,2,2; 3,3,3; 4,4,4; 5,5,5; 6,6,6; 7,7,7; 8,8,8; 9,9,9; 10,10,10; 11,11,11; 12,12,12; 13,13,13; 14,14,14; 15,15,15
SET PALETTE 0 TO G$ 
```
> Sets the text screen colors to shades of gray.

***

**FORMAT:** SET PALETTE *palette* INDEX *index* TO *rgb_values*

**Action:** As above, but entries are set starting at the specified index.

***Examples:***
```
SET PALETTE 0 INDEX 6 TO RGB$(15,15,15)
```
> Sets color entry 6 of palette 0 to white, changing text color 6 from cyan to white.

```
DEF RGBLIST P$ = 0,0,0; 0,0,$F; 0,$F,0; 0,$F,$F; $F,0,0; $F,0,$F; $F,$F,0; $F,$F,$F
SET PALETTE 1 INDEX 8 TO P$ 
```
> Sets the last eight bitmap colors to black, blue, green, cyan, red, magenta, yellow, and white.

