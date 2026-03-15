# RECT

**TYPE:** _plusBASIC v0.70i_ graphics statement

**FORMAT:** RECT ( _start-x_ , _start-y_ ) - ( _end-x_ , _end-y_ )

**Action:** Draws a rectangle on the text screen.
  - _start-x_, _start-y_, _end-x_, and _end-y_ specify the start and end positions of the line.
    - Illegal quantity error results if _start-x_ and _e<nd-x_ are less than 1 or greater than 38 in 40-column mode or 78 in 80-column mode.
  - The box is drawn in the default color, using the line drawing characters in character set 0.

<details><summary>Examples:</summary>

```
RECT (9,6)-(28,17)
```
> Prints a 20 by 12 rectangle centered on the screen using the standard line drawing characters.

</details>

**FORMAT:** RECT ( _start-x_ , _start-y_ ) - ( _end-x_ , _end-y_ ) , _drawchars_

**Action:** As above, but draws the box using the specified characters.
  - _drawchars_ is a string containing the drawing characters.
 - String length error results _drawchars_ is not exactly 9 characters long

<details><summary>Draw characters string</summary>

The box draw characters are in the string are in the following order:

 + Top left
 + Top middle
 + Top right
 + Middle left
 + Fill character
 + Middle Right
 + Bottom left
 + Bottom middle
 + Bottom right

</details>
 
<details><summary>Examples:</summary>

```
RECT (1,1)-(5,6),$"B7A3EBB5A0EAF5F0FA"
```

> Draws a 5 x 6 rectangle in the upper left corner of the screen using bloxel characters.

</details>

**FORMAT:** RECT ( _start-x_ , _start-y_ ) - ( _end-x_ , _end-y_ ) , _drawchars_ , _fgcolor_ , _bgcolor_

**Action:** As above, but draws the box using the specified colors,
  - _fgcolor_ and _bgcolor_ are the foreground and background colors, respectively.
    - Illegal quantity error results if either _fgcolor_ or _bgcolor_ are not in the range `0` through `15`.
  - _drawchars_ can be omitted, in which case the default line drawing characters will be used.

<details><summary>Examples:</summary>

```
RECT (30,20)-(38,24),$"B7A3EBB5A0EAF5F0FA",7,0
```

> Draws a white on black 9 x 5 rectangle in the lower right corner of the screen using bloxel characters.

```
RECT (1,1)-(38,5),,1,7
```

> Draws a red on white 38 by 5 rectangle at the top of the screen using line drawing characters characters.

</details>

**FORMAT:** RECT ( _start-x_ , _start-y_ ) - ( _end-x_ , _end-y_ ) , _drawchars_ , _drawcolors_

**Action:** As above, but draws the box using the specified color list.
  - _drawcolors_ is a string containing the drawing colors.
    - Each character of the string is a byte value representing the combined colors for the respective draw character.
  - String length error results _drawchars_ is not exactly 9 characters long.

  - _drawchars_ can be omitted, in which case the default line drawing characters will be used.

<details><summary>Examples:</summary>

_Coming soon._

</details>
