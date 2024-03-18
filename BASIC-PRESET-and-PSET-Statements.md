# PRESET and PSET

**_Syntax Pending_**

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** PRESET ( _x-coordinate_ , _x-coordinate_ )

**Action:** Erases a bloxel or pixel at the specified position on the screen.
  - _x-coordinate_ is the horizontal position of the bloxel or pixel.
  - _y-coordinate_ is the vertical position of the bloxel or pixel.
  - Position '(0,0)' is at the top-left of the screen.
  - `Illegal quantity error results` if _x-coordinate_ is less than 0 or greater than
    - 79 in 40 column text mode
    - 159 in 80 column text mode or 4bpp bitmap mode
    - 319 in 1bpp bitmap mode
  - `Illegal quantity error results` if _y-coordinate_ is less than 0 or greater than
    - 71 in 40 or 80 column text mode
    - 199 in 1bpp or 4bpp bitmap mode

***

# PSET

**TYPE:** _plusBASIC_ graphics statement

**FORMAT:** PSET ( _x-coordinate_ , _x-coordinate_ )

**Action:** As `PSET`, but displays a bloxel or pixel at the specified position on the screen.
  - In 40 and 80 text mode, the bloxel is drawn in the foreground color of the 2x3 character cell it occupies.
  - In 1bpp bitmap mode, the pixel is drawn in the foreground color of the 8x8 color cell it occupies.
  - In 4bpp bitmap mode, the pixel is drawn in the default color set with the COLOR statement.

***

**FORMAT:** PSET ( _x-coordinate_ , _x-coordinate_ ), _color_

**Action:** As above, with the following stipulations:
  - In 4bpp bitmap mode, the pixel is drawn in the specified color.
    - `Illegal quantity error` results if _color_ is not in the range 0 through 15.
  - In 40 or 80 column text mode, `Syntax error` results.
  - In 1bpp bitmap mode, `Missing operand error` results.

**FORMAT:** PSET ( _x-coordinate_ , _x-coordinate_ ), _fgcolor_, _bgcolor_

**Action:** As above, with the following stipulations:
  - In 1bpp bitmap mode, sets the foreground and background color of the pixel's 8x8 color cell to _fgcolor_ and _bgcolor_, respectively.
    - `Illegal quantity error` results if _fgcolor_ or _bgcolor_ are not in the range 0 through 15, or both are 0.
  - In 40 or 80 column text mode, `Syntax error` results.
  - In 4bpp bitmap mode, `Too many operands error` results.
