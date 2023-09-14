# SCREEN

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** SCREEN mode

**Action:** Sets the video display mode.
  - _mode_ is a integer in the range 0 through 47. The following modes are available:
    - 0 - Text screen only (40 x 25 characters)
    - 1 - Tilemap (64 x 32 tiles)
    - 2 - Hi-res bitmap (1 bit per pixel, 320 x 200 pixels)
    - 3 - Multicolor bitmap (4 bits per pixel, 160 x 200 pixels)
  - Additional options may be enable by adding the following numbers to _mode_:
    - +4 - Show sprites
    - +8 - Display text screen behind bitmap or tilemap screen.
    - +16 - Display text screen in front of bitmap or tilemap screen. 
    - +24 - Change border text and color control bytes from 12288 and 13312 to 13311 and 14335, respectively.

***Examples:***

` code `
> Explanation

