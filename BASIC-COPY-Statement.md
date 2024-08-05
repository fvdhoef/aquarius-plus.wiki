# COPY

**TYPE:** [_BASIC_ system statement](BASIC-Statement-and-Function-Types)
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

**TYPE:** [_plusBASIC_ system statement](BASIC-Statement-and-Function-Types)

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

***
**FORMAT:** COPY *source* , *length* TO @ *page* , *destination* _[FAST]_

**Action:** As above but copies from main memory to paged memory.
 - *page* is the page to copy to. It is an expression which can be reduced to an 8-bit integer. Allowed values are:
   - 20 for Video RAM
   - 21 for Character RAM
   - 32 to 63 for main RAM
 - *destination* is the starting address in the page to copy to.
   - It is a numeric expression which must be in the range of 0 to 16383..
 - If the copy extends beyond the end of a page, it will roll over to the next page.
   - An _Overflow error_ occurs on an attempt rollover from pages 20, 21, and 63.
 - The optional argument _FAST_ causes a fast copy with no rollover to be executed.
 - An _Illegal Quantity_ error occurs if any argument is out of its respective range.

***Examples***
` COPY $3000,2048 TO @36,$F800 `

> Copies screen and color RAM to the text screen buffer.

***
**FORMAT:** COPY @ *page* , *source* , *length* TO *destination* _[FAST]_

**Action:** As above but copies from paged memory to main memory.
 - *page* is the page to copy from. It is an expression which can be reduced to an 8-bit integer in the range 0 - 63.
 - *source* is the starting address in the page to copy from.
   - It is a numeric expression which must be in the range of 0 to 16383..
 - If the copy extends beyond the end of a page, it will roll over to the next page.
   - An _Overflow error_ occurs on an attempt to rollover from pages 20, 21, and 63.
 - The optional argument _FAST_ causes a fast copy with no rollover to be executed.
 - An _Illegal Quantity_ error occurs if any argument is out of its respective range.

***Examples***
` COPY 36,$F800,2048 TO $3000 `

> Copies the text screen buffer to screen and color RAM.

***
**FORMAT:** COPY @ *src_page* , *source* , *length* TO @ *dest_page* , *destination* _[FAST]_

**Action:** As above but copies from paged memory to paged memory.
 - *src_page* is the page to copy from and must be in the range 0 through 63.
 - *source* is the starting address in the page to copy from and must be in the range 0 to 16383.
 - *dst_page* is the page to copy from and must be either 20, 21, or in the range 0 through 63.
 - *destination* is the starting address in the page to copy to and must be in the range 0 to 16383.
 - If the copy extends beyond the end of either page, it will roll over to the next page.
   - An _Overflow error_ occurs on an attempt to rollover from pages 20, 21, and 63.
 - The optional argument _FAST_ causes a fast copy with no rollover to be executed.
 - An _Illegal Quantity_ error occurs if any argument is out of its respective range.

***Examples***
` COPY 20,$2000,1000 TO 37,$2000 `

> Copies the 1bpp bitmap color RAM to the video RAM buffer.

***
**FORMAT:** COPY @ *src_page* TO @ *dest_page*

**Action:** Copies an entire page of memory to another page of memory.
 - *src_page* is the page to copy from and must be in the range 0 through 63.
 - *source* is the starting address in the page to copy from and must be in the range 0 to 16383.
 - An _Illegal Quantity_ error occurs if any argument is out of its respective range.

**Advanced:** Whole page copy uses the LDIR machine language instruction, making it faster than paged memory address to address copies.

***Examples***
` COPY 20 TO 37 `

> Copies video RAM to the video RAM buffer.

` COPY 37 TO 20 `

> Copies the video RAM buffer to video.
