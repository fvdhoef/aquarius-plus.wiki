# DEF RGBLIST

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

**FORMAT:** DEF RGBLIST _var$_ = _rgb_values_

**Action:** Creates an RGB color list.
 - _var$_ is a simple string variable.
 - *rgb_values* is a series of semi-colon separated _RGB triplets_. 
   - Each _RGB triplet_ is a red, green, and blue value separated with commas.

<details><summary>Example:</summary>

` DEF RGBLIST R$ = 15,0,0; 0,15,0; 0,0,15 `
> Creates an RGB color list consisting of the colors red, green, and blue. 

</details>

# LOAD PALETTE

**TYPE:** [_plusBASIC_ disk statement](BASIC-Statement-and-Function-Types)

**FORMAT:** LOAD PALETTE *palette* , *filespec*

**Action:** Loads palette definition from SD card and writes it to palette.
 - *palette* is the palette number to be loaded (see [SET PALETTE](BASIC-SET-PALETTE-Statement)).
 - *filespec* is a string expression containing an optional path and the full file name.
 - `File not found error` results if the specified file does not exist.
 - `Overflow error` results if the file length is not exactly 32 or 64 bytes.

<details><summary>Example:</summary>

``` 
LOAD PALETTE 0,"grayscale.pal" 
```
> Reads file `grayscale.pal` and writes contents to palette 0.

</details>

***
**FORMAT:** LOAD PALETTE *palette* , *filespec* , ASC

**Action:** As above, but reads an ASCII text files containing six-digit RGB hex values.

<details><summary>File format:</summary>

 * The file must contain multiple lines of ASCII text. 
 * Any lines matching one of the following formats is parsed as an RGB value:
   * Lines starting with `#` (as of v0.23c) or `$` (as of v0.27b).
     * `Bad file error` occurs if such line is less than 7 characters long or characters 2 through 7 are not hexadecimal digits.
     * Any characters after the six-digit hexadecimal value are ignored.
   * Lines exactly 6 characters long (as of v0.27b).
     * `Bad file error` occurs if the line contains any characters that are not hexadecimal digits.
   * Lines exactly 8 characters long beginning with hex digits `FF` (as of v0.27b).
     * `Bad file error` occurs if the rest of characters that are not hexadecimal digits.
 * All other lines are ignored.
 * `Bad file error` occurs if the number of RGB values parsed is not exactly 32.

</details>

***
**FORMAT:** LOAD PALETTE *palette* , *filespec* , HEX

**Action:** As above, but reads a file containing a 64 character hex string.

 * `Bad file error` occurs if the file is not exactly 64 bytes long or contains any non hex-digit characters.

***
# SET PALETTE

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

**FORMAT:** SET PALETTE *palette* TO *rgb_list*

**Action:** Sets one or more palette entries to the specified colors.
 - *palette* is the palette to modify (0 through 3).
   - Screen 0 (text) always uses palette 0.
   - Screen 1 (bitmap) always uses palette 1.
   - `Illegal quantity` results if *palette* is not between 0 and 3.
 - *rgb_list* is a string of RGB values created with the `DEF RGBLIST` statement.

<details><summary>Example:</summary>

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

</details>

***
**FORMAT:** SET PALETTE *palette* INDEX *index* TO *rgb_values*

**Action:** As above, but entries are set starting at the specified index.

<details><summary>Example:</summary>

```
SET PALETTE 0 INDEX 6 TO RGB$(15,15,15)
```
> Sets color entry 6 of palette 0 to white, changing text color 6 from cyan to white.

```
DEF RGBLIST P$ = 0,0,0; 0,0,$F; 0,$F,0; 0,$F,$F; $F,0,0; $F,0,$F; $F,$F,0; $F,$F,$F
SET PALETTE 1 INDEX 8 TO P$ 
```
> Sets the last eight bitmap colors to black, blue, green, cyan, red, magenta, yellow, and white.

</details>


***
# RESET PALETTE

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

**FORMAT:** RESET PALETTE *palette*

**Action:** Sets the specified palette to the [default palette](#the-default-palette)
 - *palette* is the palette to modify (0 through 3).
   - `Illegal quantity` results if *palette* is not between 0 and 3.

# RGB

**TYPE:** [_plusBASIC_ graphics function](BASIC-Statement-and-Function-Types)

**FORMAT:** RGB( _red_ , _green_ , _blue_ )

**Action:** Returns an integer representing a single RGB palette entry.
   - _red_, _green_, and _blue_ are integer expressions specifying the intensity of each primary color.
   - Illegal quantity results if any argument is not in the range 0 through 15.

<details><summary>Example:</summary>

` RGB(0,0,0) `
> Returns 0 (black)

` RGB$(15,15,15) `
> Returns 4095 (white)

</details>

***
# RGB$

**TYPE:** [_plusBASIC_ graphics function](BASIC-Statement-and-Function-Types)

**FORMAT:** RGB$( _red_ , _green_ , _blue_ )

**Action:** Returns a two-byte binary string containing a single RGB palette entry.
   - _red_, _green_, and _blue_ are integer expressions specifying the intensity of each primary color.
   - Illegal quantity results if any argument is not in the range 0 through 15.

<details><summary>Example:</summary>

` RGB$(0,0,0) `
> Returns an RGB$ string representing the color black.

` RGB$(15,15,15) `
> Returns an RGB$ string representing the color white.

</details>

***
## The Default Palette

| Index |  RGB  | Color   |  Index |  RGB  | Color        | 
| :---: | :---: | :------ | :----: | :---: | :----------- | 
| **0** | _111_ | Black   |  **8** | _CCC_ | Grey         |
| **1** | _F11_ | Red     |  **9** | _3BB_ | Dark Cyan    |
| **2** | _1F1_ | Green   | **10** | _C2C_ | Dark Magenta |  
| **3** | _FF1_ | Yellow  | **11** | _419_ | Dark Blue    |
| **4** | _22E_ | Blue    | **12** | _FF7_ | Light Yellow |
| **5** | _F1F_ | Magenta | **13** | _2D4_ | Dark green   |
| **6** | _3CC_ | Cyan    | **14** | _B22_ | Dark red     |
| **7** | _FFF_ | White   | **15** | _333_ | Dark grey    |
