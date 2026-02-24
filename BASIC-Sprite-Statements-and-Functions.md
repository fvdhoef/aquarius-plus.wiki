# DEF ATTRLIST

**TYPE:** _plusBASIC v0.12_ string statement

**FORMAT:** DEF ATTRLIST _var$_ = _attribute_list_

**Action:** Creates a string list of tile attributes.
 - _var$_ is a simple string variable which will contain the list.
 - _attribute_list_ is a comma-separated list of [tile attributes](BASIC-Tile-Statements-and-Functions#tile-attributes).

<details><summary>Examples</summary>

```
DEF ATTRLIST A$ = 64, 68, 66 `
```
> Creates an attribute list of 
 - priority
 - priority and vertical flip
 - priority and horizontal flip

```
DEF ATTRLIST A$ = "PH", "PV", "PD",
```
> Creates an attribute list of 
 - priority and horizontal flip
 - priority and vertical flip
 - priority and double height

</details>

***
# APPEND ATTRLIST

**TYPE:** _plusBASIC v0.27i_ string statement

**FORMAT:** APPEND ATTRLIST _var$_ = _attribute_list_

**Action:** As `DEF ATTRLIST` but appends to the string list.

***
# DEF PALETTELIST

**TYPE:** _plusBASIC v0.15_ graphics statement

**FORMAT:** DEF PALETTELIST _var$_ = _palette_list_

**Action:** Creates a color palette list.
 - _var$_ is a simple string variable which will contain the list.
 - palette_list is a comma-separated list of palette numbers.
     - _[Illegal Quantity error](plusBASIC-Error-Messages)_ results if the palette number is not in the range `0` through `3`.

<details><summary>Example</summary>

***
 DEF PALETTELIST C$ = 2,2,3 `
> Creates a color palette list consisting of palette numbers 2, 2, and 3. 

</details>

***
# APPEND PALETTELIST

**TYPE:** _plusBASIC v0.27i_ string statement

**FORMAT:** APPEND PALETTELIST _var$_ = _attribute_list_

**Action:** As `DEF PALETTELIST` but appends to the string list.

***
# DEF TILELIST

**TYPE:** _plusBASIC v0.12_ string statement

**FORMAT:** DEF TILELIST _var$_ = _tile_list_

**Action:** Creates a color index list.
 - _var$_ is a string variable or string array element.
 - tile_list is a comma-separated list of tile indexes in the range 0 through 511.

<details><summary>Example</summary>

```
DEF TILELIST A$ = 13, 13, 14
```
> Creates a tile list consisting of tile indexes 13, 13, and 14.

</details>

***
# APPEND TILELIST

**TYPE:** _plusBASIC v0.27i_ string statement

**FORMAT:** APPEND TILELIST _var$_ = _attribute_list_

**Action:** As `DEF TILELIST` but appends to the string list.

***
# DEF SPRITE

**TYPE:** _plusBASIC v0.12_ graphics statement

**FORMAT:** DEF SPRITE _spritedef_ , _def_list_

Action: Creates a _sprite definition_ data structure.
 - This data structure specifies the spritles that comprise the sprite, and their relative positions.
 - _spritedef_ is the string variable that will contain the _sprite definition_.
 - _def_list_ is a series of _spritle specifiers_ separated by semicolons.
 - Each _spritle specifier_ consists of three byte values:
   - The spritle number (`0` through `63`).
   - The spritle X-offset.
   - The spritle Y-offset.

_plusBASIC v0.24b enhancement_

**FORMAT:** DEF SPRITE _spritedef_ , ^ _stringvar_

Action: As above, but creates the _sprite definition_ from a string list.
  - _stringvar_ is a binary string containing a series of _spritle specifiers_ 
  - Each _spritle specifier_ consist of 3 bytes: spritle number, X-offset and Y-offset.

<details><summary>Examples</summary>

```
100 D1$=$"010000":'Spritle 1, X-offset 0, Y-Offset 0
102 D2$=$"020800":'Spritle 2, X-offset 8, Y-Offset 0
104 D3$=$"030008":'Spritle 3, X-offset 0, Y-Offset 8
108 D$=D1$+D2$+D3$
120 DEF SPRITE S$ = ^D$
```

</details>

_plusBASIC v0.25a enhancement_

**FORMAT:** DEF SPRITE _spritedef_ , ( _width_ , _height_ ) , _spritle_

Action: As above, but creates a rectangular _sprite definition_.
  - _width_ is the width of the sprite in tiles.
  - _height_ is the height of the sprite in tiles.
  - Error 5, `Illegal quantity` results if _width_ x _height_ + _spritle_ > 64.
  - The sprite will be _width_ x 8 pixels wide and _height_ x 8 pixels tall.

# SET SPRITE

**TYPE:** _plusBASIC_ graphics statement

**FORMAT:** SET SPRITE _spritedef_ _commandlist_

**Action:** Sets the properties of a sprite.
  - _spritedef_ is a string containing the sprite definition.
  - _commandlist_ is a series of the following commands that set various properties of the sprite.
    - **ATTR** _attrlist_ 
      - _attrlist_ is a string of attributes to created with the **DEF ATTRLIST** statement.
    - **PALETTE** _palletelist_
      - _palletelist_ is a string of palette numbers created with the **DEF PALETELIST** statement.
    - **TILE** _tilelist_ 
      - _tilelist_ is a string of tiles indexes created with the **DEF TILELIST** statement.
    - **ON**
      - Enables the sprite, making it visible on the screen.
    - **OFF**
      - Disables the sprite, making it no longer visible.
    - **POS** _x_ , _y_
      - Moves the sprite to screen pixel coordinate _x_ , _y_.

<details><summary>Examples</summary>

` SET SPRITE S$ TILE T$ ATTR A$ POS X,Y ON `
> Sets tile and attributes for the individual spritles, positions the sprite at coordinates _X_,_Y_ and enables the sprite.

` SET SPRITE S1$ POS X1,Y1; S2$ X2,Y2; S3$ X3,Y3 `
> Moves sprites _S1$_, _S2$_, and _S3$_ to coordinates (_X1_,_Y1_), (_X2_,_Y2_), and (_X3_,_Y3_), respectively.

</details>

**FORMAT:** SET SPRITE * _command_ 

**Action:** Sets properties of all spritles.
  - _command_ can be either of the following.
    - **CLEAR**
      - Clears all spritles, setting all of their properties to 0.
    - **OFF**
      - Disables all spritles, making them no longer visible.

<details><summary>Examples</summary>

` SET SPRITE * OFF `
> Disables all spritles.

` SET SPRITE * CLEAR `
> Clears all spritles.

</details>

**FORMAT:** SET SPRITE # _spritle_ _commandlist_

**Action:** Sets the properties of a sprite.
  - _spritedef_ is the spritle to be set.
  - _commandlist_ is a series of the commands that set various properties of the sprite.

<details><summary>Commands</summary>

 - **ATTR** [tile attributes](BASIC-Tile-Statements-and-Functions#tile-attributes) 
   - Specifies the spritle's tile propeties.
 - **PALETTE** palette number.
   - Specifies the palette to use when displaying the sprite.
 - **TILE** tile id 
   - Specifies the tile to be displayed by the spritle.
 - **ON**
   - Enables the spritle, making it visible on the screen.
 - **OFF**
   - Disables the spritle, making it no longer visible.
  - **POS** _x_ , _y_
    - Moves the spritle to screen pixel coordinate _x_ , _y_.
</details>

***
# RESET SPRITE

_Coming soon._

***
# GETSPRITE$

**TYPE:** _plusBASIC_ graphics function

**FORMAT:** GETSPRITE$ ( _spritedef_ )

**Action:** Returns a string containing the properties of all the spritles in a sprite.
  - _spritdef_ is a string containing a sprite definition created with the DEF SPRITE statement.
  - Returns a binary string containing 5 bytes for each spritle in the sprite.

<details><summary>Result String</summary>

| Offset  | Description |
| :-----: | :---------- |
| **0-1** | X-position  |
|	 **2**  | Y-position  |
|	**3-4** | Attrs+Tile  |

|  Bits   | Description    |
| :-----: | :------------- |
| **0-8** | Tile Index     |
|	 **9**  | Flip Horzontal |
|	**10**  | Flip Vertical  |
|	**11**  | Double Height  |
|	**14**  | Priority       |
|	**15**  | Enable         |

</details>

<details><summary>Example</summary>

 - _**Warning:** This code has not been tested._
```
700 REM 'Print Sprite Properties
710 GS$=GETSPRITE$(S$)
720 FOR I=1 TO LEN(GS$) STEP 5
730 PRINT " X: ";WORD(GS$,I);
735 PRINT " Y: ";ASC(GS$,I+2);
740 GA=WORD(GS$,I+3)
750 PRINT "Tile:";GA AND 511;
760 PRINT "FlipH:";ABS(BIT(GA,9));
765 PRINT "FlipV:";ABS(BIT(GA,10));
770 PRINT "DHeight:";ABS(BIT(GA,11));
780 PRINT "Priority:";ABS(BIT(GA,14));
785 PRINT "Enabled:";ABS(BIT(GA,15));
```

</details>
