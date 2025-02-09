# DEF ATTRLIST

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***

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
     - _Illegal quantity error_ occurs if a numeric _attribute_ is greater than 256 or string _attribute_ contains any character other than the ones listed.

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
# DEF PALETTELIST

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

**FORMAT:** DEF PALETTELIST _var$_ = _palette_list_

**Action:** Creates a color palette list.
 - _var$_ is a simple string variable which will contain the list.
 - palette_list is a comma-separated list of palette numbers.
   - _Illegal quantity error_ results if the palette number is not in the range `0` through `3`.

<details><summary>Examples</summary>

 DEF PALETTELIST C$ = 2,2,3 `
> Creates a color palette list consisting of palette numbers 2, 2, and 3. 

</details>
