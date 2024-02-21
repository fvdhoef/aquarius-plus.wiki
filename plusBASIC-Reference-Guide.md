# plusBASIC Reference Guide #

***This PAGE is in ACTIVE development. Thank you for your patience as we balance coding with documentation.***

## Tutorials ##
- **[plusBASIC Sprite Tutorial](BASIC-Sprite-Tutorial)**

## BASIC Programming Guide ##

- **[Numeric and String Literals](BASIC-Numeric-and-String-Literals)**
- **[Variable and Arrays](BASIC-Variable-and-Arrays)**
- **[Expressions and Operators](BASIC-Expressions-and-Operators)**
- **[Line Numbers and Labels](Line-Numbers-and-Labels)**

## Statements and Functions ##

  - **[ASC and ASC$](BASIC-ASC-Function)** - Converts string to ASCII code or hexadecimal string to binary string.
  - **[CALL](BASIC-CALL-Statement)** - Executes machine code.
  - **[CLS](BASIC-CLS-Statement)** - Clears the screen.
  - **[COMPARE](BASIC-COMPARE-Function)** - Compares two arrays or sections of memory,
  - **[COPY](BASIC-COPY-Statement)** - Copies the text screen to the printer, or memory from one address to another.
  - **[DATE$](BASIC-DATE-and-TIME-Functions)** - Returns the current date.
  - **[DATETIME$](BASIC-DATE-and-TIME-Functions)** - Returns the current date and time.
  - **[DEEK](BASIC-PEEK-and-DEEK-Functions)** - Reads an integer from memory.
  - **_DEF Statements_**
    - **[DEF ATTRLIST](BASIC-DEF-ATTRLIST-Statement)** - Creates a string containing a list of sprite or tile attributes.
    - **[DEF PALETTELIST](BASIC-DEF-PALETTELIST-Statement)** - Creates a string containing a list of color palette numbers.
    - **[DEF RGBLIST](BASIC-DEF-RGBLIST-Statement)** - Creates a string containing a list of RGB values.
    - **[DEF TILELIST](BASIC-DEF-TILELIST-Statement)** - Creates a string containing a list of tile numbers.
  - **[DOKE](BASIC-POKE-and-DOKE-Statements)** - Writes an integer to memory.
  - **_FILL Statements_**
    - **[FILL SCREEN](BASIC-FILL-SCREEN-Statement)** - Fill part of or entire tilemap with a single tile and attributes.
    - **[FILL TILEMAP](BASIC-FILL-TILEMAP-Statement)** - Fill part of or entire entire with a single character and color.
  - **[GET SCREEN](BASIC-GET-SCREEN-Statement)** - Copies rectangular section of text screen data to an array.
  - **[GET TILEMAP](BASIC-GET-TILEMAP-Statement)** - Copies rectangular section of tilemap data to an array or string.
  - **[GETPALETTE$](BASIC-GETPALETTE-Function)** - Returns a string containing the RGB values of a color palette.
  - **[GETSPRITE$](BASIC-GETSPRITE-Function)** - Returns a string containing the properties of each of the spritles in a sprite.
  - **[GETTILE$](BASIC-GETTILE-Function)** - Returns a string containing the pixel data of a tile.
  - **[HEX$](BASIC-HEX-Function)** - Converts an integer to a hexadecimal string.
  - **[IN](BASIC-IN-Function)** - Reads from a Z80 I/O port.
  - **LIST$** - Returns untokenized BASIC line.
  - **[LOAD](BASIC-LOAD-Statement)** - Loads a file from the SD card into memory.
    - **[LOAD CHRSET](BASIC-CHRSET-Statements#load-chrset)** - Loads character ROM file into alternate character set buffer.
    - **[LOAD FNKEYS](BASIC-LOAD-FNKEYS-Statement)** - Loads function key definitions from the SD card.
    - **[LOAD PALETTE](BASIC-LOAD-PALETTE-Statement)** - Reads palette from the SD card.
    - _LOAD PT3_ - Loads PT3Player file from the SD card.
    - _LOAD SAMPLE_ - Loads digitized audio sample from SD card.
    - **LOAD SCREEN** - Loads text screen from the SD card.
  - **[LOCATE](BASIC-LOCATE-Statement)** - Moves the text screen cursor,
  - **[ON](BASIC-ON-Statement)** - Branches based on an expression or when an error occurs.
  - **[OUT](BASIC-OUT-Statement)** - Writes to a a Z80 I/O port.
  - **[PAUSE](BASIC-PAUSE-Statement)** - Suspends program execution.
  - **[PEEK and PEEK$](BASIC-PEEK-and-DEEK-Functions)** - Reads a byte or string from memory.
    - **PEEKCOLOR** - Reads a byte from Color RAM.
    - **PEEKCOLOR$** - Reads a string from Color RAM.
    - **PEEKSCREEN** - Reads a byte from Screen RAM.
    - **PEEKSCREEN$** - Reads a string from Screen RAM.
  - **PLAY** - Plays sounds or music.
    - **[PLAY PT3](BASIC-PLAY-PT3-Statement)** - Asynchronously plays a PT3 music file.
    - **[PLAY SAMPLE](BASIC-PLAY-SAMPLE-Statement)** - Plays 8-bit digital audio stored at a specific page/memory address.
  - **[POKE](BASIC-POKE-and-DOKE-Statements)** - Writes a byte or string to memory.
    - **[POKE COLOR](BASIC-POKE-SCREEN-and-POKE-COLOR-Statements)** - Writes a byte or string to Color RAM.
    - **[POKE SCREEN](BASIC-POKE-SCREEN-and-POKE-COLOR-Statements)** - Writes a byte or string to Screen RAM.
  - **[PUT SCREEN](BASIC-PUT-SCREEN-Statement)** - Copies screen data from an array to a rectangular section of the text screen.
  - **[PUT TILEMAP](BASIC-PUT-TILEMAP-Statement)** - Copies tilemap data from an array or strinf to a rectangular section of the tilemap.
  - **[RGB$](BASIC-RGB-Function)** - Returns a string containing an color palette entry.
  - **[SAVE](BASIC-SAVE-Statement)** - Saves a file from memory to the SD card.
    - **SAVE FNKEYS** - Saves function key definitions to the SD card.
    - **[SAVE PALETTE](BASIC-SAVE-PALETTE-Statement)** - Writes palette to the SD card.
    - **SAVE SCREEN** - Saves text screen to the SD card.
  - **[SCREEN](BASIC-SCREEN-Statement)** - Sets the video mode.
  - **SCREEN** - Returns the current video mode.
  - **_SET Statements_**
    - **[SET COLOR](BASIC-SET-COLOR-Statement)** - Enables color printing mode and selects colors.
    - **[SET FAST](BASIC-SET-FAST-Statement)** - Enables or disables turbo mode.
    - **[SET FNKEY](BASIC-SET-FNKEY-Statement)** - Sets function key autotype text.
    - **[SET PALETTE](BASIC-SET-PALETTE-Statement)** - Sets the colors in a color palette.
    - **[SET SAVE](BASIC-SET-SAVE-Statement)** - Sets default BASIC Program SAVE mode.
    - **[SET SPRITE](BASIC-SETSPRITE-Statement)** - Sets sprite properties.
    - **[SET TILE](BASIC-SET-TILE-Statement)** - Sets tile pixel data.
    - **[SET TILEMAP](BASIC-SET-TILEMAP-Statement)** - Sets tilemap scroll offset or tile within tilemap.
  - **[TIME$](BASIC-DATE-and-TIME-Functions)** - Returns the current time.
  - **[TIMER](BASIC-TIMER-Pseudovariable)** - Sets or returns countdown timer value.
  - **[USE CHRSET](BASIC-CHRSET-Statements#use-chrset)** - Switches between standard and alternate character sets.
  - **VER() and VER$()** - Returns system or plusBASIC version.

