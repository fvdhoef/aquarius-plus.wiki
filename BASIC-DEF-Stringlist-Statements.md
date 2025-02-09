# DEF ATTRLIST

**TYPE:** [_plusBASIC_ string statement](BASIC-Statement-and-Function-Types)

**FORMAT:** DEF ATTRLIST _var$_ = _attribute_list_

**Action:** Creates a string list of tile attributes.
 - _var$_ is a simple string variable which will contain the list.
 - attribute_list is a comma-separated list of tile or spritle _attributes_.
   - Each _attribute_ can be a numeric or (_as of **v0.23v**_) string expression.
     - The value of a numeric _attribute_ value can be calculated by adding the following values for each desired property:
       - `2` = Horizontal Flip
       - `4` - Vertical Flip
       - `8` - Double Height (sprite only)
       - `64` - Priority 
     - A string _attribute_ may contain one or more of the following letters, either upper or lowercase:
       - `H` - Horizontal Flip
       - `V` - Vertical Flip
       - `D` - Double Height (sprite only)
       - `P` - Priority 
     -   - _[Illegal Quantity error](plusBASIC-Error-Messages)_ results if a numeric _attribute_ is greater than 256 or string _attribute_ contains any character other than the ones listed.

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
# DEF BYTELIST

**TYPE:** [_plusBASIC_ string statement](BASIC-Statement-and-Function-Types)

**FORMAT:** DEF BYTELIST _var$_ = _byte_list_

**Action:** Creates a string list of 8-bit numbers.
  - Each number will be stored as one characters, making the resulting string length the same as that of the list.
  - _[Illegal Quantity error](plusBASIC-Error-Messages)_ results if number is not in the range -256 through 255.
  - Numbers less than 0 are treated as twos-complement, resulting in binary value of 256 + number.

***
# DEF INTLIST

**TYPE:** [_plusBASIC_ string statement](BASIC-Statement-and-Function-Types)

**FORMAT:** DEF INTLIST _var$_ = _integer_list_

**Action:** Creates a string list of 16-bit numbers.
  - Each number will be stored as two characters, making the resulting string length twice that of the list.
  - _[Illegal Quantity error](plusBASIC-Error-Messages)_ results if number is not in the range -65535 through 65535.
  - Numbers less than 0 are treated as twos-complement, resulting in binary value of 65536 + number.

***
# DEF PALETTELIST

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

**FORMAT:** DEF PALETTELIST _var$_ = _palette_list_

**Action:** Creates a color palette list.
 - _var$_ is a simple string variable which will contain the list.
 - palette_list is a comma-separated list of palette numbers.
     - _[Illegal Quantity error](plusBASIC-Error-Messages)_ results if the palette number is not in the range `0` through `3`.

<details><summary>Example</summary>

 DEF PALETTELIST C$ = 2,2,3 `
> Creates a color palette list consisting of palette numbers 2, 2, and 3. 

</details>

***
# DEF TILELIST

**TYPE:** [_plusBASIC_ string statement](BASIC-Statement-and-Function-Types)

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