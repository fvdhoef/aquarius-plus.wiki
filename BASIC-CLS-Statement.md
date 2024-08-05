# CLS

**TYPE:** [_Extended BASIC_ I/O statement](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-Statement-and-Function-Types)

***

**FORMAT:** CLS

**Action:** Clears the screen and moves the cursor to the top left position of the screen.
  - Fills screen RAM with spaces.
  - If a `SET COLOR` statement is in effect, color RAM is filled with the specified colors those colors.
  - Otherwise color RAM is filled with foreground and background colors 0 and 6, respectively.

***Examples of keyword type:***

` CLS `
> Clears screen with default colors and moves the cursor to the top left position of the screen.

***
_plusBASIC enhancement_ 

**TYPE:** [_plusBASIC_ I/O statement](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-Statement-and-Function-Types)

**FORMAT:** CLS _fgcolor_ , _bgcolor_

**Action:** Clears the screen with the specified colors and moves the cursor to the top left position of the screen.
 - Fills screen RAM with spaces and color RAM with foreground and background colors _fgcolor_ and _bgcolor_, respectively.

