# PSET

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** PRESET ( _x-coordinate_ , _x-coordinate_ )

**Action:** Erases a bloxel or pixel at the specified position on the screen.
  - _x-coordinate_ is the horizontal position of the bloxel or pixel.
  - _y-coordinate_ is the vertical position of the bloxel or pixel.
  - Position '(0,0)' is at the top-left of the screen.
  - Illegal quantity error results if _x-coordinate_ is less than 0 or greater than
    - 79 in 40 column text mode
    - 159 in 80 column text mode or 4bpp bitmap mode
    - 319 in 1 bpp bitmap mode

***

# PSET

**TYPE:** _plusBASIC_ graphics statement

**FORMAT:** PSET ( _x-coordinate_ , _x-coordinate_ )

**Action:** As `PSET`, but displays a bloxel or pixel at the specified position on the screen.
  - In 40 and 80 text mode, the bloxel is drawn in the foreground color of the 2x3 character cell it occupies.
  - In 1bpp bitmap mode, the pixel is drawn in the foreground color of the 8x8 color cell it occupies.
  - In 4bpp bitmap mode, the pixel is drawn in the default color set with the COLOR statement.
