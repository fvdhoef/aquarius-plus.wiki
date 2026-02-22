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

**Action:** As above, but draws the box using the specified charachters.
  - _drawchars_ is a string containing the drawing characters.
 - String length error results _drawchars_ is not exactly 9 characters lon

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

> Draws a 5 x 6 rectangle in the upper left hand corner of the screen using bloxel characters.

</details>
