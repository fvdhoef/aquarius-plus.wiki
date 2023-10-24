# plusBASIC Reference Guide #

***This PAGE is in ACTIVE development. Thank you for your patience as we balance coding with documentation.***

## Tutorials ##
- **[plusBASIC Sprite Tutorial](BASIC-Sprite-Tutorial)**

## Constants and Variables ##
Constants are the data values that you put in your BASIC statements. BASIC uses these values to represent data during statement execution. **plusBASIC** can recognize and manipulate three types of constants:
- **[Integer Numbers](Integer-Constants)**
- **[Floating-Point Numbers](Floating-Point-Constants)**
- **[Strings](String-Constants)**

## Statements and Functions ##

### Working ###
  - **[ASC and ASC$](BASIC-ASC-Function)** - Converts string to ASCII code or hexadecimal string to binary string.
  - **[CALL](BASIC-CALL-Statement)** - Executes machine code.
  - **[CLS](BASIC-CLS-Statement)** - Clears the screen.
  - **[COPY](BASIC-COPY-Statement)** - Copies the text screen to the printer, or memory from one address to another.
  - **[DATE$](BASIC-DATE-and-TIME-Functions)** - Returns the current date.
  - **[DATETIME$](BASIC-DATE-and-TIME-Functions)** - Returns the current date and time.
  - **[DEF ATTRLIST](BASIC-DEF-ATTRLIST-Statement)** - Creates a string containing a list of sprite or tile attributes.
  - **[DEF PALETTELIST](BASIC-DEF-PALETTELIST-Statement)** - Creates a string containing a list of color palette numbers.
  - **[DEF RGBLIST](BASIC-DEF-RGBLIST-Statement)** - Creates a string containing a list of RGB values.
  - **[DEF TILELIST](BASIC-DEF-TILELIST-Statement)** - Creates a string containing a list of tile numbers.
  - **[FILL SCREEN](BASIC-FILL-SCREEN-Statement)** - Fill part of or entire tilemap with a single tile and attributes.
  - **[FILL TILEMAP](BASIC-FILL-TILEMAP-Statement)** - Fill part of or entire entire with a single character and color.
  - **[GETPALETTE$](BASIC-GETPALETTE-Function)** - Returns a string containing the RGB values of a color palette.
  - **[GETSPRITE$](BASIC-GETSPRITE-Function)** - Returns a string containing the properties of each of the spritles in a sprite.
  - **[GETTILE$](BASIC-GETTILE-Function)** - Returns a string containing the pixel data of a tile.
  - **[HEX$](BASIC-HEX-Function)** - Converts an integer to a hexadecimal string.
  - **[IN](BASIC-IN-Function)** - Reads from a Z80 I/O port.
  - **[LOAD](BASIC-LOAD-Statement)** - Loads a file from the SD card into memory.
  - **[LOAD CHRSET](BASIC-LOAD-CHRSET-Statement)** - Loads character set file.
  - **[LOCATE](BASIC-LOCATE-Statement)** - Moves the text screen cursor,
  - **[ON](BASIC-ON-Statement)** - Branches based on an expression or when an error occurs.
  - **[OUT](BASIC-OUT-Statement)** - Writes to a a Z80 I/O port.
  - **[PEEK, PEEKINT, and PEEK$](BASIC-PEEK-Function)** - Reads from a location in memory.
  - **[POKE and POKEINT](BASIC-POKE-Statement)** - Writes to a location in memory.
  - **[PUT SCREEN](BASIC-PUTSCREEN-Statement)** - Copies screen data from an array to a rectangular section of the text screen.
  - **[RGB$](BASIC-RGB-Function)** - Returns a string containing an color palette entry.
  - **[SCREEN](BASIC-SCREEN-Statement)** - Sets which screen(s) are displayed.
  - **[SET PALETTE](BASIC-SETPALETTE-Statement)** - Sets the colors in a color palette.
  - **[SET SPRITE](BASIC-SETSPRITE-Statement)** - Sets sprite properties.
  - **[SET TILE](BASIC-SETTILE-Statement)** - Sets tile pixel data.
  - **[TIME$](BASIC-DATE-and-TIME-Functions)** - Returns the current time.
  - **[USE CHRSET](BASIC-USE-CHRSET-Statement)** - Switches between built in and custom character ROMs.

### In Development ###
  - **[GET SCREEN](BASIC-GETSCREEN-Statement)** - Copies rectangular section of text screen data to an array.
  - **[SET FAST](BASIC-SET-FAST-Statement)** - Enables or disables turbo mode.
