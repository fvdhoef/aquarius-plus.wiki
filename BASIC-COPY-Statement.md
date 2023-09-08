# COPY

**TYPE:** _BASIC_ system statement
***
**FORMAT:** COPY

**Action:** Copies the text screen to the printer.
 - If no printer is attached, COPY will execute, but produce no output.

**Advanced:** The COPY statement assumes an original Aquarius 40 column printer is attached. It sends the entire 1000 bytes of screen RAM to the printer, with no carriage returns or line feeds. If used with a non-compatible printer, it will print a continuous stream of characters, and any characters outside the range of ASCII codes 32 through 126 will produce unpredictable results.

***Examples:***

` COPY `
> Prints a copy of the current text screen.


***
_plusBASIC enhancements_

**FORMAT:** COPY *source* , *length* TO *destination*

**Action:** Copies bytes from one part of main memory to another.
 - *source* is the starting address to copy from.
 - *length* is the number of bytes to copy.
 - *destination* is the starting address to copy to.
 - If the two *source* through *length* and *destination* through *length* overlap, COPY will handle it correctly.

**Advanced:** Main memory copy uses the LDIR or LDDR machine language instruction, making it faster than paged memory address to address copies.

***Examples:***
` COPY $3000,1000 TO $8000 `
> Copies screen RAM to main memory addresses 32768 through 33667.

` COPY $3000,2048 TO $8000 `
> Copies screen and color RAM to main memory addresses 32768 through 34815.
