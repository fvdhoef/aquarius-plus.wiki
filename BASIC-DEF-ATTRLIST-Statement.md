# DEF ATTRLIST

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** DEF ATTRLIST _var$_ = _attribute_list_

**Action:** Creates a string list of tile attributes.
 - _var$_ is a simple string variable.
 - attribute_list is a comma-separated list of tile or sprite attribute values.
   - Each attribute values is calculated by adding the following numbers for each attribute to be set:
      - 64 - Priority (Sprite only)
      - 8 - Double Height (sprite only)
      - 4 - Vertical Flip
      - 2 = Horizontal Flip

<details><summary>Example:</summary>

` DEF ATTRLIST A$ = 64, 68, 66 `
> Creates an attribute list of 
 - priority
 - priority + vertical flip
 - priority + horizontal flip

</details>