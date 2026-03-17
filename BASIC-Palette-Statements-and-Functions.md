# DEF RGBLIST

**TYPE:** _plusBASIC v0.15_ graphics statement

**FORMAT:** DEF RGBLIST _var$_ = _rgb_list_

**Action:** Creates an RGB color list.
 - _var$_ is a simple string variable.
 - *rgb_list* is a series of semi-colon separated [_rgb_specs_](#rgb-specs)

<details><summary>Examples:</summary>

```
DEF RGBLIST R$ = 0,0,0;15,0,0;0,15,0;15,15,0;0,0,15;15,0,15;0,15,15;15,15,15
```
> Creates an RGB color list consisting of the colors black, red, green, yellow, blue, magenta, cyan, and white.

```
DEF RGBLIST G$="000";"111";"222";"333";"444";"555";"666";"777";"888";"999";"AAA";"BBB";"CCC";"DDD";"EEE";"FFF"
```
> Creates a grayscale RGB color list. 

```
DEF RGBLIST C$ = "000000";"0000AA";"00AA00";"00AAAA";"AA0000";"AA00AA";"AA5500";"AAAAAA";"555555";"5555FF";"55FF55";"55FFFF";"FF5555";"FF55FF";"FFFFFF";"FFFF55"
```
> Creates am RGB color list containing the CGA palette.

</details>

## RGB Specs

An _rgb_spec_ is used to specify an RGB value. It may take on of the following forms:
   - An _rgb triplet_ consisting of decimal red, green, and blue value separated with commas.
     - `Illegal quantity error` results if any of the values are not in the range 
   - A string containing red, green, and blue values in one of the following formats:
     - A two byte string containing a single RGB value as returned by the `GETPALETTE` function
     - Three hexadecimal digits, representing the red, green, and blue values, respectively.
     - Six decimal digits consisting of three two digit values for red, green, and blue.
       - Only the first digit of each two digit value is significant; the second is ignored.
     - `Empty string error` results if the string has a length of 0
     - `Illegal quantity error` results if the string contains characters that are not hexadecimal digits or its length is not 3 or 6/

***
# APPEND RGBLIST

**TYPE:** _plusBASIC v0.27i_ graphics statement

**FORMAT:** Append RGBLIST _var$_ = _rgb_list_

**Action:** As `DEF RGBLIAT` but appends to the RGB color list.

***
# LOAD PALETTE

**TYPE:** _plusBASIC v0.19n_ disk statement

**FORMAT:** LOAD PALETTE *palette* , *filespec*

**Action:** Loads palette definition from a file and writes it to the specified palette.
 - *palette* is the palette number to be loaded (see [SET PALETTE](#SET-PALETTE)).
 - *filespec* is a string expression containing an optional path and the full file name.
 - If the file is 32 bytes long, it is assumed to be a binary palette definition as returned by `GET_PALLETE$()`.
 - If the file is 64 bytes long. it is assumed to be hexadecimal representation of a binary palette definition.
 - `File not found error` results if the specified file does not exist.
 - `Overflow error` results if the file length is not exactly 32 or 64 bytes.

<details><summary>Example:</summary>

``` 
LOAD PALETTE 0,"grayscale.pal" 
```
> Reads file `grayscale.pal` and writes contents to palette 0.

</details>

***
# SAVE PALETTE

**TYPE:** _plusBASIC v0.19n_ disk statement

**FORMAT:** SAVE PALETTE *palette* , *filespec*

**Action:** Saves specified palette definition to a file.
 - *palette* is the palette number to be saved (see [SET PALETTE](#SET-PALETTE)).
 - *filespec* is a string expression containing an optional path and the full file name.
 - The resulting file is 32 bytes long and contain the binary palette definition as returned by `GET_PALLETE$()`.

<details><summary>Example:</summary>

``` 
SAVE PALETTE 2,"rgb.pal" 
```
> Writes contents of palette 2 to file `rgb.pal`

</details>

***
# SET PALETTE

**TYPE:** _plusBASIC_ graphics statement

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

**TYPE:** _plusBASIC v0.19n_ graphics statement

**FORMAT:** RESET PALETTE _palette_

**Action:** Sets the specified palette to the [default palette](#the-default-palette)
 - *palette* is the palette to modify (0 through 3).
   - `Illegal quantity` results if *palette* is not between 0 and 3.

_plusBASIC v0.71i enhancement_

**FORMAT:** RESET PALETTE \*

**Action:**  Sets all 4 palettes to the [default palette](#the-default-palette)

***
# GETPALETTE$

**TYPE:** _plusBASIC v0.15n_ graphics function

**FORMAT:** GETPALETTE$ ( _palette_ )

**Action:** Returns the RGB values in the specified palette.
  - _palette_ is a palette number in the range 0 through 3.
  - Returns a 32 character binary string containing 16 RGB values.

<details><summary>Examples:</summary>

```
P$ = GETPALETTE$(P)
PRINT HEX$({P$)
```
> Prints the contents of palette 0 as a hexadecimal string.

```
SET PALETTE 1 TO GETPALETT$(0)
```
> Copies palette 0 to palette 1.

</details>

_plusBASIC v0.27i_ enhancement_

**FORMAT:** GETPALETTE$ ( _palette_ , _index_ )

**Action:** Returns the RGB value of the specified palette entry.
  - _palette_ is a palette number in the range 0 through 3.
  - _index_ is a palette index in the range 0 through 15.
  - Returns a 2 character binary string containing the entry's RGB value.

<details><summary>Examples:</summary>

```
E$=GETPALETTE$(0,1)
PRINT RGBDEC$(E$,' ')
```
> Prints the red, green, and blue values, respectively, of index I of color palette P.

</details>

***
# RGB

**TYPE:** _plusBASIC v0.22_ graphics function

**FORMAT:** RGB ( _rgb_spec_ )

**Action:** Returns an integer representing a single RGB value.
   - _[_rgb_spec_](#rgb-specs) specifies the red, green, and blue values.

<details><summary>Examples:</summary>

` RGB(7,15,4) `
> Returns 2036 (aquamarine).

` RGB("FFD") `
> Returns 4093 (beige).

` RGB("A52A2A") `
> Returns 2594 (brown).

</details>

**FORMAT:** RGB ( _rgb_string_, _delimiter_ )

**Action:** Returns an integer representing a single RGB value.
   - _rgb_string_ is a string containing decimal red, green, and blue values separated by a delimiter.
   - _delimiter_ is a string or byte value that specifies the delimiter character.
     - If the string is more than two characters long, the first character is used.
   - The red, green, and blue values are each divided by 16 to create the entry.
   - `Illegal quantity error` results if any value is not in the range 0 through 255, inclusive, _rgb_string_ does not conform to the above format, or _delimiter_ is a number not in the range 0 through 255, inclusive.

<details><summary>Examples:</summary>

```
RGB("230,230,250",",")
```
> Returns 3823 (lavender).

```
RGB("250 240 230",32)
```
> Returns 4804 (linen).

</details>

***
# RGB$

**TYPE:** _plusBASIC v0.22_ graphics function

**FORMAT:** RGB$ ( _rgb_spec_ )

**Action:** Returns a two character binary string representing a single RGB value.
   - _[_rgb_spec_](#rgb-specs) specifies the red, green, and blue values.

<details><summary>Example:</summary>

```
RGB$(7,15,0)
```
> Returns binary string `$"F001"` (chartreuse).

```
RGB$("FD0")
```
> Returns binary string `$"D00F"` (gold).

```
RGB$("4B0082")
```
> Returns binary string `$"0804"` (indigo).

</details>

**FORMAT:** RGB$ ( _rgb_string_, _delimiter_ )

**Action:** As **RGB (** _rgb_string_**,** _delimiter_ **)**, but returns a two byte binary string.

<details><summary>Example:</summary>

```
10 P$=0
20 FOR I=0 TO 15
30 P$=P$+RGB$(A$[I],9)
40 NEXT I
```
> Converts array `A$()` containing a tab-delimited RGB value in each element to an Aquarius<sup>+</sup> palette in `P$`.

</details>

***
# RGBR

**TYPE:** _plusBASIC v0.71f_ graphics function

**FORMAT:** RGBR ( _rgb_spec_ )

**Action:** Returns an integer representing the red component of an RGB value.
   - _[_rgb_spec_](#rgb-specs) specifies the red, green, and blue values.

<details><summary>Example:</summary>

```
R$=RGB$(1,2,3)
PRINT GRBR(R$)
```
> Prints `1`

</details>

***
# RGBG

**TYPE:** _plusBASIC v0.71f_ graphics function

**FORMAT:** RGBG ( _rgb_spec_ )

**Action:** Returns an integer representing the green component of an RGB value.
   - _[_rgb_spec_](#rgb-specs) specifies the red, green, and blue values.

<details><summary>Example:</summary>

```
R$=RGB$(1,2,3)
PRINT GRBG(R$)
```
> Prints `2`

</details>

***
# RGBB

**TYPE:** _plusBASIC v0.71f_ graphics function

**FORMAT:** RGBG ( _rgb_spec_ )

**Action:** Returns an integer representing the blue component of an RGB value.
   - _[_rgb_spec_](#rgb-specs) specifies the red, green, and blue values.

<details><summary>Example:</summary>

```
R$=RGB$(1,2,3)
PRINT GRBB(R$)
```
> Prints `3`

</details>

***
# RGBDEC$

**TYPE:** _plusBASIC v0.27b_ graphics function

**FORMAT:** RGBDEC$ ( _rgb_val_ )

**Action:** Returns a string of comma-separated decimal numbers representing a single RGB value.
  - _rgb_val_ is a two byte binary string containing the RGB value.
  - The resulting string contains the red, green, and blue values, respectively.

<details><summary>Examples:</summary>

```
R$ = RGB$(1,2,3)
PRINT RGBDEC$(R$)
```
> Prints `1,2,3`

```
PRINT RGBHEX$($"5604")
```
> Prints `4,5,6`

</details>

***
**FORMAT:** RGBDEC$ ( _rgb_val_ , _char_ )

**Action:** As above, but the specified character is used as the delimiter.
  - _char_ can be either
    - A number between 0 and 255
    - A string, the first character of which is used.

<details><summary>Examples:</summary>

```
RGBDEC$($"8907",9)
```
> Returns `\"7\t8\t9"'.

```
PRINT RGBDEC$($"BC0A"," ")
```
> Prints `170 187 204`

</details>

***
# RGBHEX$

**TYPE:** _plusBASIC v0.27b_ graphics function

**FORMAT:** RGBHEX$ ( _rgb_val_ )

**Action:** Returns a six digit string of hexadecimal numbers representing a single RGB value.
  - _rgb_val_ is a two byte binary string containing a single RGB value.
  - The resulting string consists of the red, green, and blue values, each repeated twice.

<details><summary>Examples:</summary>

```
R$ = RGB$(1,2,3)
PRINT RGBHEX$(R$)
```
> Prints `112233`

```
PRINT RGBHEX$($"5604")
```
> Prints `445566`

</details>

***
**FORMAT:** RGBHEX$ ( _rgb_val_ , _char_ )

**Action:** As above, but the specified character is prepended to the string.
  - _char_ can be either
    - A number between 0 and 255
    - A string, the first character of which is used.

<details><summary>Examples:</summary>

```
PRINT RGBHEX$($"8907",64)
```
> Prints `@778899`

```
PRINT RGBHEX$($"BC0A","#")
```
> Prints `#AABBCC`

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
