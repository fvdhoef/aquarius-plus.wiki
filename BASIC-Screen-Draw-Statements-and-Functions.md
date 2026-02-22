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

&#33;


</details>