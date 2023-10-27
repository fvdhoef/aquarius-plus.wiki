# SCREEN

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** SCREEN  *[text_screen]* , *[text_page]* , *[graphic_mode]* , *[sprites]* , *[wide_screen]* , *[text_priority]* , *[remap_border]* 

**Action:** Sets the video output mode.
-  The parameters are positional, but are all optional.
    - If a parameter is not specified, that setting is not changed.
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
      - *sprites* - enables sprite display if `1`, and disables it if `0`.
      - *wide_screen* - sets the screen to 80 column mode if 1, and 40 column mode if `0`.
      - *text_priority* - displays the text screen in front of the graphics screen if `1`, and behind it if `0`.
      - *remap_border* - maps the bytes that set the screen character and color
        - '0' maps the screen character and color to the first bytes of screen and color RAM, respectively
        - '1' maps the screen character and color to the last bytes of screen and color RAM, respectively
- In direct mode, the screen is set to 40 column text mode with all other options disabled.

***Examples:***

` SCREEN 0,2,0 `
> Displays the only the 1bpp bitmap screen.

` SCREEN 1,0,0,1,0 `
> Displays the default 40 column text screen and sprites, with the graphics screen disabled.

` SCREEN 1,,3,,0,1 `
> Displays the 40 column text screen in front of the 4bpp bitmap screen.

` SCREEN ,1 `
> Selects the secondary screen RAM page.

` SCREEN ,,,,1 `
> Sets the text screen to 80 column mode.
