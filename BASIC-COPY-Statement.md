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

**FORMAT:** COPY *source* , *length* TO @ *page* , *destination*

**Action:** As above but copies from main memory to paged memory.
 - *page* is the page to copy to. The allowed pages are:
   - 20 for Video RAM
   - 21 for Character RAM
   - 32 to 63 for main RAM
 - *destination* is the starting address to in the page to copy to.
   - It is a numeric expression which must be in the range of 0 to 16383..
 - If the copy extends beyond the end of a page, it will roll over to the next page.
   - An _Overflow error_ occurs on an attempt rollover from pages 20, 21, and 63.
 - An _Illegal Quantity_ error occurs if any argument is out of its respective range.

***Examples***
` COPY $3000,2048 TO @36,$F800 `

> Copies screen and color RAM to the text screen buffer.
