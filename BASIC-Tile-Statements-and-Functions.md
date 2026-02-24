# SET TILE

**TYPE:** _plusBASIC_ graphics statement

**FORMAT:** SET TILE _tile_ TO _tiledata_

**Action:** Populates the pixels in a tile.
 - _tile_ is the tile number in the range 0 through 511.
 - _tiledata_ is string containing the binary pixel color indexes

<details><summary>Example</summary>

```
SET TILE 128 TO $"FFFFFFFFF0000000FF0000000FF0000000FF0000000FF0000000FF0000000FFFFFFFFF"
```
> Sets tile 128 to an unfilled square with color index 15.
</details>

**FORMAT:** SET TILE _tileno_ TO CHR _char_ , _fg_color_ , _bg_color_

**Action:** Creates a tile from a character definition in Character RAM.
  - _tileno_ is the index of the tile to be populated.
  - _char_ is the character the character to be copied. It can be either:
    - A numeric byte value.
      - Error 5, Illegal quantity, results if _char_ is less than `0` or greater than `255`.
    - A string, in which case the first character is used.
      - Error 31, Empty string, results if the string has a length of `0`.
  - _fg_color_ and _bg_color_ are the color indexes to use for pixels copied from foreground and background pixels in the character definition.
  - _bg_color_ is the color index to use for pixels that copied from background pixels in the character definition.
    - Error 5, Illegal quantity, results if _fg_color_ or _bg_color_ are less than `0` or greater than `15`.

<details><summary>Examples</summary>

```
SET TILE 200 TO CHR 0,7,0
```
> Copies the character definition from ASCII character to 0 (English Pound) to tile 200, using white on black pixels.
```
..7777..
..7.....
..7.....
.7777...
..7.....
.77.....
7.7.77..
........
```

</details>

**FORMAT:** SET TILE \* _strarray_

**Action:** Populates the pixels in multiple tiles.
  - _strarray_ is a string array containing tile indexes and tile data.
    - Each element of the array is a binary string containing a 2 byte tile index followed by 32 bytes of pixel data.

<details><summary>Examples</summary>

```
A$(0)=WORD$(200)+$"..888888..844444..844444..888888....7777....8444....8444....8444"
A$(1)=WORD$(201)+$"88888...444448..444448..88888...77.......8....11.81111...8....11"
A$(2)=WORD$(202)+$"...84444...84444...84444...77777.88888888FFFFFFF8FFFFFFF.8888888"
A$(3)=WORD$(203)+$"448.....4448....44448...788888......77..8....88.8...8FF8.....88."

SET TILE *A$
```
> Sets tiles `200`,`201`,`202`, and `203` to the specified tile definitions.
</details>

***
# GETTILE$

**TYPE:** _plusBASIC_ graphics function

**FORMAT:** GETTILE$ ( _tile_ )

**Action:** Returns the pixel date of the specified tile.
  - _tile_ is a tile number in the range 0 through 155.
  - Returns a 32 character binary string containing the tile pixels.

<details><summary>Example</summary>

```
T$ = GETTILE$(13)
SET TILE 130
```
> Copies the tile data from tile `13` to tile `130`.
</details>

# TILEOFFSET

**TYPE:** _plusBASIC_ graphics function

**FORMAT:** TILEOFFSET

**Action:** Returns the first available tile number for the current graphics mode.
  - If no graphics mode is enabled, the first tile number for tilemap mode is returned.

<details><summary>Examples</summary>

```
PRINT TILEOFFSET
```
> Prints ` 288` if 1bpp mode is active or ` 500` if 2bpp mode is active. Otherwise, prints ` 128`.
</details>

**FORMAT:** TILEOFFSET ( _gfxmode_ )

**Action:** Returns the first available tile number for the specified graphics mode.
  - _gfxmode_ is the graphics mode as used in the second parameter of the `SCREEN` statement.  
  - Error 5, Illegal quantity, results if _gfxmode_ is less than 0 or greater than 3.

<details><summary>Examples</summary>

```
PRINT TILEOFFSET(0)
```
> Prints ` 128`

```
PRINT TILEOFFSET(1)
```
> Prints ` 128`

```
PRINT TILEOFFSET(2)
```
> Prints ` 288`

```
PRINT TILEOFFSET(3)
```
> Prints ` 500`
</details>

***
# Tile Attributes

Tile attributes are used to modify the appearance of a tile when used in a tilemap or sprite. 
- Attributes for a sprite can be specified as:
  - A numeric byte value calculated by adding the following values for each desired property:
    - `2` = Horizontal Flip
    - `4` = Vertical Flip
    - `8` - Double Height (sprite only)
  - The value `0` resets all properties.
  - Error 5, Illegal Quantity, results if the byte value is less than `0` or greater than `255`
  - A string containing one or more of the following letters, either upper or lowercase:
    - H - Horizontal Flip
    - V - Vertical Flip
    - D - Double Height (sprite only)
    - P - Priority
  - The string `""` resets all properties.
  - Error 5, Illegal Quantity, results if the string contains any character other than the ones listed.
