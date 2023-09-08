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


**FORMAT:** KEYWORD *address*

**Action:** descriptive text
 - 
 - 
 - 

***Examples:***

` code `
> Explanation

***

_plusBASIC enhancement_

**FORMAT:** KEYWORD [args]

