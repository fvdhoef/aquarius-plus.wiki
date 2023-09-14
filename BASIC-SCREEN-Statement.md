# SCREEN

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** SCREEN *mode*

**Action:** Sets the video output mode.
 - *mode* is one of the following:
   - 0 - Text
   - 1 - Tilemap
   - 2 - High resolution bitmap
   - 3 - Multicolor bitmap
 - Add 4 to *mode* to enable sprites.
 - Add 8 to *mode* to display the text screen behind a tilemap or bitmap screen.
 - Add 16 to *mode* to display the text screen in front of a tilemap or bitmap screen.
-  Add 24 to change border text and color control bytes from 12288 and 13312 to 13311 and 14335, respectively.

***Examples:***

` SCREEN 2 `
> Displays hi resolution bitmap screen only.

` SCREEN 4 `
> Displays text screen with sprites enabled.

` SCREEN 19 `
> Displays multicolor bitmap with text screen in front of it.
