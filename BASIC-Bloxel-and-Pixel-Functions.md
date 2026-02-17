# PSET

**TYPE:** _plusBASIC_ graphics statement

**FORMAT:** PSET ( _x-coordinate_ , _y-coordinate_ )

**Action:** Draws a bloxel or pixel at the specified position on the screen.
  - _x-coordinate_ is the horizontal position of the bloxel or pixel.
  - _y-coordinate_ is the vertical position of the bloxel or pixel.
  - Position '(0,0)' is at the top-left of the screen.
  - In 40 and 80 text mode, the bloxel is drawn in the foreground color of the 2x3 character cell it occupies.
  - In 1bpp bitmap mode, the pixel is drawn in the foreground color of the 8x8 color cell it occupies.
  - In 4bpp bitmap mode, the pixel is drawn in the default color set with the COLOR statement.
  - Error `5`, _Illegal quantity_ results` if _x-coordinate_ is not in the range:
    - `0` through `79` in 40 column text mode
    - `0` through `159` in 80 column text mode or 4bpp bitmap mode
    - `0` through `319` in 1bpp bitmap mode
  - Error `5`, _Illegal quantity_ results` if _y-coordinate_ is not in the range:
    - `0` through `71` in 40 or 80 column text mode
    - `0` through `199` in 1bpp or 4bpp bitmap mode

---
**FORMAT:** PSET ( _x-coordinate_ , _y-coordinate_ ) , _color_

**Action:** As above, but draws the pixel in the specified color.
  - _color_ is the color index to use.
  - Error `5`, _Illegal quantity_ results` if _color_ is not in the range `0` through `15`.
  - In 4bpp bitmap mode, the pixel is drawn in the specified color.
  - In 40 or 80 column text mode all pixels in the 2x3 character block are set to the specified color.
  - In 1bpp bitmap text mode all pixels in the 8x8 colormap block are set to the specified color.

**FORMAT:** PSET ( _x-coordinate_ , _y-coordinate_ ) , XOR

**Action:** As above, but toggles the pixel.
  - If the specified pixel is blank, it will be drawn.
  - If the pixel is currently drawn it will be erased.
  - Error `5`, _Illegal quantity_ results` in 4bpp bitmap mode.

---
# PRESET

**TYPE:** _plusBASIC_ graphics statement

**FORMAT:** PRESET ( _x-coordinate_ , _y-coordinate_ )

**Action:** As PSET, but erases a bloxel or pixel at the specified position on the screen.

---

# POINT

**TYPE:** _plusBASIC_ graphics function

**FORMAT:** POINT ( _x-coordinate_ , _y-coordinate_ )

**Action:** Returns the status of the bloxel or pixel at the specified position on the screen.
  - In 40 and 80 text mode, returns `1` if the bloxel is set, or `0` if it is reset.
  - In 1bpp bitmap mode, returns `1` if the pixel is set, or `0` if it is reset.
  - In 4bpp bitmap mode, returns the color of the pixel (`0` if it is reset).
  - _x-coordinate_ and _y-coordinate_ have the same range restrictions as [`PSET`](#PSET)

---

# POSX

**TYPE:** _plusBASIC_ graphics function

**FORMAT:** POSX

Action: Returns the current bloxel or pixel X-position.
  - This the _x-coordinate_ of the last `PSET` or `PRESET` <!-- future `LINE`, `CIRCLE`, `DRAW`--> command.
  - Set to 0 by CLEAR BITMAP and cold start.

# POSY

**TYPE:** _plusBASIC_ graphics function

**FORMAT:** POSY

Action: Returns the current bloxel or pixel Y-position.
  - This the _y-coordinate_ of the last `PSET` or `PRESET` <!-- future `LINE`, `CIRCLE`, `DRAW`--> command.
  - Set to 0 by CLEAR BITMAP and cold start.

---
# LINE

**TYPE:** _plusBASIC v0.70d_ graphics statement

**FORMAT:** LINE ( _start-x_ , _start-y_ ) - ( _end-x_ , _end-y_ ) 

**Action:** Draws a line of bloxels or pixels on the screen.
  - _start-x_, _start-y_, _end-x_, and _end-y_ specify the start and end positions of the line.
    - These parameters are subject to the same restrictions as the `PSET` command.
  - The color of the line is determined in the same manner as the `PSET` command.

---
**FORMAT:** LINE ( _start-x_ , _start-y_ ) - ( _end-x_ , _end-y_ ) , _line_option_

**Action:** As above, but draws the line in the specified color.
  - _line_option_ can be any of the following:
    - A color as used with the `PSET` statement
    - `PRESET`, which erases the line
    - `XOR`, which toggles each pixel in the line
  - Each pixel is drawn as if with the corresponding `PSET` or `PRESET` statement.

---
**FORMAT:** LINE ( _start-x_ , _start-y_ ) - ( _end-x_ , _end-y_ ) , _line_option_, RECT

**Action:** As above, but draws an unfilled rectangle.
  - _line_option_ can be blank, in which case the default mode is used.

---
**FORMAT:** LINE ( _start-x_ , _start-y_ ) - ( _end-x_ , _end-y_ ) , _line_option_, FILL

**Action:** As above, but draws an unfilled rectangle.
  - _line_option_ can be blank, in which case the default mode is used.

