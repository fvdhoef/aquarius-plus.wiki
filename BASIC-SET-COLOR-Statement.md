# SET COLOR

**TYPE:** [_plusBASIC_ graphics statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** SET COLOR _fgcolor_ , _bgcolor_ ...

**Action:** Enables color text printing mode and sets the text colors.
  - _fgcolor_ is the foreground color and _bgcolor_ is the background color.
  - All text displayed by the PRINT statement will have the specified foreground and background colors.
  - When the screen scrolls, the colors will scroll with it and the bottom line will be filled with the selected background color.
  - `CLS` with no operands will clear the screen using the selected colors.

***

**FORMAT:** SET COLOR OFF

**Action:** Disables color text printing, restoring the default BASIC behavior.
  - Using `PRINT CHR$(11)` to clear the screen will also disable color printing.

