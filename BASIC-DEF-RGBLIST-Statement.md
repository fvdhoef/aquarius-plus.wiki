# DEF RGBLIST

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** DEF RGBLIST _var$_ = _rgb_values_

**Action:** Creates an RGB color list.
 - _var$_ is a simple string variable.
 - *rgb_values* is a series of semi-colon separated _RGB triplets_. 
   - Each _RGB triplet_ is a red, green, and blue value separated with commas.

***Example:***

` DEF RGBLIST R$ = 15,0,0; 0,15,0; 0,0,15 `
> Creates an RGB color list consisting of the colors red, green, and blue. 
