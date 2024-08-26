# POKE SCREEN and POKE COLOR

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

---

**FORMAT:** POKE SCREEN _offset_ , _byte_ 

**Action:** Writes a byte to Screen RAM.
  - _offset_ is the location in Screen RAM.
    - Must be in the range 0 through 1023 in 40 column mode, or 0 through 2047 in 80 column mode.
    - 0 is the upper left character of the screen.
    - 999 (40 column mode) or 1999 (80 column mode) is the lower right character of the screen.
  - _byte_ is the ASCII value of the character to be displayed.
  - `Illegal quantity` results if either operand is not in the required range.

***Example:***

` POKE SCREEN 499,64 `
> Displays `@` in the center of the screen in 40 column mode. 

---

# POKE COLOR

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

---

**FORMAT:** POKE COLOR _offset_ , _byte_ 

**Action:** Writes a byte to Color RAM.
  - _offset_ is the location in Color RAM.
    - Must be in the range 0 through 1023 in 40 column mode, or 0 through 2047 in 80 column mode.
    - 0 is the upper left character cell of the screen.
    - 999 (40 column mode) or 1999 (80 column mode) is the lower right character cell of the screen.
  - _byte_ is the color value 
  - `Illegal quantity` results if either operand is not in the required range.

