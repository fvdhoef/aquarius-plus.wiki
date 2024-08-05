# COLOR

**_Coming Soon_**

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** COLOR _fgcolor_ , _bgcolor_

**Action:** Set default bitmap screen colors for CLEAR BITMAP in 40 and 80 column text and 1bpp bitmap modes.
  - _fgcolor_ is the foreground color.
  - _bgcolor_ is the background color. 
  - `Illegal quantity error` results if either _fgcolor_ or _bgcolor_ is not in the range 0 through 15.

***

**FORMAT:** COLOR _color_

**Action:** Set default bitmap screen color for drawing pixels in 4bpp bitmap modes.
  - `Illegal quantity error` results if _color_ is not in the range 0 through 15.

