# SCREEN

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** SCREEN  *[text_screemn]* , *[text_page]* , *[graphic_mode]* , *[sprites]* , *[wide_screen]* , *[text_priority]* , *[remap_border]* 

**Action:** Sets the video output mode.
  -  The parameters are positional, but are all optional. If a parameter is not specified, that setting is not changed.
  - *text_screen* enables the text screen if `1`, and disables it if `0`.
  - *text_page* selects which pages of screen memory to used.
    - In 40 column mode:
      - `0` selects the default text screen.
      - `1` selects the secondary text screen.
    - In 80 column mode:
      - `0` selects the 2Kb screen RAM.
      - `1` selects the 2Kb color RAM.
  - *graphics_mode* specifies which graphics mode to use.
      - `0` disables graphics mode.
      - `1` selects Tilemap mode.
      - `2` selects 1bpp Bitmap mode.
      - `3` selects 4bpp Bitmap mode.



***Examples:***

` SCREEN 2 `
> Displays hi resolution bitmap screen only.

` SCREEN 4 `
> Displays text screen with sprites enabled.

` SCREEN 19 `
> Displays multicolor bitmap with text screen in front of it.
