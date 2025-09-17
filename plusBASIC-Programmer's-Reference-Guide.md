# plusBASIC Programmer's Reference Guide

## plusBASIC Programming Concepts

- **[Numeric and String Literals](BASIC-Numeric-and-String-Literals#broken)**
- **[Variable and Arrays](BASIC-Variable-and-Arrays)**
- **[Line Numbers and Labels](Line-Numbers-and-Labels)**

## plusBASIC Operators
 - **[Arithmetic Operators](BASIC-Expressions-and-Operators#arithmetic-operators)** - `+` `-` `*` `/` `MOD` `^` 
 - **[Relational Operators](BASIC-Expressions-and-Operators#relational-operators)** - `=` `<>` `<` `>` `<=` `>=` 
 - **[Logical Operators](BASIC-Expressions-and-Operators#logical-operators)** - `NOT` `OR` `AND` `XOR`
 - **[String Operators](BASIC-Expressions-and-Operators#string-operations)** - `+` `%`  

## plusBASIC Statements and Functions

_**Note:**  This is a work in progress.  Please mind the dust while we flesh out these reference materials.

### Math Functions
 - **[ABS()](BASIC-Math-Functions#ABS) and [SGN()](BASIC-Math-Functions#SGN)** - Return absolute value  and signum of argument.
 - **[INT()](BASIC-Math-Functions#INT)** - Return expression rounded down to nearest integer.
 - **[RND()](BASIC-Math-Functions#RND)** - Return new or previous psuedo-random number or seeds the random number generator.
 - **[SIN()](BASIC-Math-Functions#SIN), [COS()](BASIC-Math-Functions#COS), [TAN()](BASIC-Math-Functions#TAN), [ATN()](BASIC-Math-Functions#ATN)** - Return sine, cosine, tangent, and arctangent of argument.
 - **[SQR()](BASIC-Math-Functions#AQR), [LOG()](BASIC-Math-Functions#LOG), and [EXP()](BASIC-Math-Functions#EXP)** - Return square root, natural logarithm, and argument to the power of _e_.

### String Statements and Functions
 - **[LEFT$()](BASIC-String-Functions#LEFT) and [RIGHT$()](BASIC-String-Functions#RIGHT)** - Return left and right sections of a string.
 - **[MID$()](BASIC-String-Functions#MID)** - Return or replace section of string
 - **[STRING$()](BASIC-STRING-Function)** - Create string of repeated character.
 - **[TRIM$()](BASIC-String-Functions#TRIM), [TRIML$()](BASIC-String-Functions#TRIML), and [TRIML$()](BASIC-String-Functions#TRIML)** - Remove characters from one or both ends of a string.
 - **[FILEDIR$()](BASIC-String-Functions#FILEDIR), [FILEEXT$()](BASIC-String-Functions#FILEEXT), [TRIMDIR$()](BASIC-String-Functions#TRIMDIR) and [TRIMEXT$()](BASIC-String-Functions#TRIMEXT)** - Extract and remove path or extension from filespec.
 - **[DEF BYTELIST](BASIC-Stringlist-Statements#def-bytelist) and [DEF INTLIST](BASIC-Stringlist-Statements#def-intlist)** - Create a string list of 8-bit or 16-bit values.

### Conversion Functions
 - **[ASC()](BASIC-Conversion-Functions#ASC) and [CHR$()](BASIC-Conversion-Functions#ASC)** - Convert string to and from numeric ASCII code.
 - **[BYTE()](BASIC-Conversion-Functions#BYTE)** - Convert character in string to signed byte.
 - **[HEX$()](BASIC-Conversion-Functions#HEX), [ASC$()](BASIC-Conversion-Functions#ASC-1) and [DEC()](BASIC-Conversion-Functions#ASC-1)** - Convert byte, integer or ASCII string to and from hexadecimal string,
 - **[LWR()](BASIC-Conversion-Functions#LWR), [LWR$()](BASIC-Conversion-Functions#LWR-1), [UPR()](BASIC-Conversion-Functions#LWR), and [UPR$()](BASIC-Conversion-Functions#UPR-1)** - Convert string or ASCII code to lowercase or uppercase.
 - **[STR$()](BASIC-Conversion-Functions#STR) and [VAL()](BASIC-Conversion-Functions#VAL)** - Convert number to and from ASCII string.
 - **[WORD()](BASIC-Conversion-Functions#WORD), [WORD$()](BASIC-Conversion-Functions#WORD-1), and [INT()](BASIC-Conversion-Functions#INT)** - Convert unsigned or unsigned integer to and from two character decimal string.

### Variable, Array, and Memory Statements and Functions
 - **[CLEAR](BASIC-Variable-and-Memory-Statements-and-Functions#CLEAR)** - Clear BASIC workspace or array data.
 - **[COMPARE](BASIC-Variable-and-Memory-Statements-and-Functions#COMPARE)** - Compare numeric arrays or sections of memory.
 - **[COPY](BASIC-Variable-and-Memory-Statements-and-Functions#COPY)** - Copy bytes from one block of memory to another.
 - **[LEN()](BASIC-Variable-and-Memory-Statements-and-Functions#LEN)** - Return length of string or array.

### Keyboard Statements and Functions
 - **[GETKEY](BASIC-KEY-Functions#GETKEY) and [GETKEY$](BASIC-KEY-Functions#GETKEY-1)** - Wait for a keypress.
 - **[INKEY](BASIC-KEY-Functions#INKEY), [INKEY$](BASIC-KEY-Functions#INTKEY-1), [LWRKEY](BASIC-KEY-Functions#LWRKEY), [LWRKEY$](BASIC-KEY-Functions#LWRKEY-1), [UPRKEY](BASIC-KEY-Functions#UPRKEY), [UPRKEY$](BASIC-KEY-Functions#UPRKEY-1)** - Return last keypress.
 - **[KEY](BASIC-KEY-Functions#KEY)** - Check for keypress(es).

### Filesystem Statements and Functions
 - **[CD](BASIC-Filesystem-Statements-and-Functions#CD) and [CD$](BASIC-Filesystem-Statements-and-Functions#CD-1)** - Change, display, or return current filesystem path.
 - **[DEL](BASIC-Filesystem-Statements-and-Functions#DEL)** - Delete file or directory.
 - **[DIR](BASIC-Filesystem-Statements-and-Functions#DIR)** - Display directory contents.
 - **[MKDIR](BASIC-Filesystem-Statements-and-Functions#MKDIR)** - Create new directory.

### File I/O Statements and Functions
 - **[LOAD](BASIC-LOAD-Statement)** - Load program or data from file.
 - **[SAVE and APPEND](BASIC-SAVE-and-APPEND-Statements)** - Save program or data or append data to file.

### Palette Statements and Functions
 - **[DEF RGBLIST](BASIC-PALETTE-Statements-and-Functions#def-rgblist)** - Define a binary string list of RGB values.
 - **[LOAD PALETTE](BASIC-PALETTE-Statements-and-Functions#load-palette) and [SAVE PALETTE](BASIC-PALETTE-Statements-and-Functions#save-palette)** - Load or save palette from or to file. 
 - **[SET PALETTE](BASIC-PALETTE-Statements-and-Functions#set-palette) and [RESET PALETTE](BASIC-PALETTE-Statements-and-Functions#reset-palette)** - Set  or reset palette RGB values.
 - **[GETPALETTE()](BASIC-PALETTE-Statements-and-Functions#set-palette)** - Return palette RGB values.
 - **[RGB()](BASIC-PALETTE-Statements-and-Functions#rgb) and [RGB$()](BASIC-PALETTE-Statements-and-Functions#rgb-1)** - Convert an RGB triplet oy string an integer RGB value.
 - **RGBDEC$() and RGBHEX$()** - Convert an integer RGB value to a string of decimal or hexadecimal red, green, and blue values.

### Text Screen Statements and Functions
 - **[COPY](BASIC-Screen-IO-Statements-and-Functions#COPY)** - Copy text screen to serial printer or to and from paged memory.
 - **[LOAD SCREEN](BASIC-Screen-IO-Statements-and-Functions#load-screen) and [SAVE SCREEN](BASIC-Screen-IO-Statements-and-Functions#save-screen)** - Load or save text screen contents from or to file. 
 - **[LOCATE](BASIC-Text-Cursor-Statements-and-Functions#LOCATE), [CURSOROFFSET](BASIC-Text-Cursor-Statements-and-Functions#CURSOROFFSET), [CURSORX](BASIC-Text-Cursor-Statements-and-Functions#CURSORX), and [CURSORY](BASIC-Text-Cursor-Statements-and-Functions#CURSORY)** - Set or return cursor location.
 - **[SET BORDER](BASIC-Screen-Statements-and-Functions#set-color) and [RESET BORDER](BASIC-Screen-Statements-and-Functions#reset-border)** - Set or reset border character and colors.
 - **[GETBORDERCHR](BASIC-Screen-Statements-and-Functions#getborderchr), [GETBORDERCHR$](BASIC-Screen-Statements-and-Functions#getborderchr-1), 
[GETBORDERCOLOR](BASIC-Screen-Statements-and-Functions#getbordercolor), and [GETBORDERCOLOR$](BASIC-Screen-Statements-and-Functions#getbordercolor-1)** - 
Get current border character or colors.
 - **[SET COLOR](BASIC-Screen-Statements-and-Functions#set-color) and [GETCOLOR](BASIC-Screen-Statements-and-Functions#getcolor)** - Set or get default screen printing colors.
 - **[SET CURSOR](BASIC-Text-Cursor-Statements-and-Functions#SET-CURSOR), and [CLEAR CURSOR](BASIC-Text-Cursor-Statements-and-Functions#CLEAR-CURSOR)** - Enable or disable display of cursor on screen or temporarily hide the cursor.

### Bitmap Graphics Statements and Functions
 - **[COLOR](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-Bitmap-Statements-and-Functions#color)** - Set bitmap screen drawing colors.
 - **[LOAD BITMAP](BASIC-BITMAP-File-Statements#load-bitmap), [LOAD COLORMAP](BASIC-BITMAP-File-Statements#load-colormap), [SAVE BITMAP](BASIC-BITMAP-File-Statements#save-bitmap), and [SAVE COLORMAP](BASIC-BITMAP-File-Statements#save-colormap)** - Load or save bitmap data.

### Sprite and Tilemap Statements and Functions
 - **[DEF ATTRLIST](BASIC-Stringlist-Statements#def-attrlist), [DEF PALETTELIST](BASIC-Stringlist-Statements#def-palletelist) and [DEF TILELIST](BASIC-Stringlist-Statements#def-tilelist)** - Create a string list of spritle/tile attributes, palette numbers, or tile indexes.
 - **[DEF SPRITE](BASIC-SPRITE-Statements-and-Functions#def-sprite), [SET SPRITE](BASIC-SPRITE-Statements-and-Functions#set-sprite) and [GETSPRITE$](BASIC-SPRITE-Statements-and-Functions#setsprite)** - Create a sprite definition and set and return sprite properties.
 - **[SET TILE](BASIC-SET-TILE-Statement) and [GETTILE$](BASIC-GETTILE$-Function)** - Write and read tile definition to and from Video RAM.
 - **[LOAD TILESET](BASIC-Tile-File-Statements#load-tileset), and [SAVE TILESET](BASIC-Tile-File-Statements#save-tileset)** - Load or save tilemap from or to file. 
 - **[LOAD TILEMAP](BASIC-Tile-File-Statements#load-tilemap), and [SAVE TILEMAP](BASIC-Tile-File-Statements#save-tilemap)** - Load or save tilemap definitions from file. 
 - **[FILL TILEMAP](BASIC-FILL-TILEMAP-Statement)** - Fill tilemap with specified tile, attributes and palette.
 - **[GET TILEMAP](BASIC-GET-TILEMAP-Statement) and [PUT TILEMAP](BASIC-PUT-TILEMAP-Statement)** - Copy clip from array or string variable from and to tilemap.
 - **[SET TILEMAP](BASIC-SET-TILEMAP-Statement) and TILEMAP()** - Set and return tilemap cell contents.
 - **[SET TILEMAP OFFSET](BASIC-SET-TILEMAP-Statement), TILEMAPX, and TILEMAPY** - Set and return tilemap scroll position.
 - **TILEOFFSET and TILEOFFSET()** - Return first available tile index.

### System Statements and Functions
  - **[RUN](BASIC-RUN-Command-and-ARGS-Functions#RUN)** - Execute a program in memory or load and execute a program file.
  - **[ARGS](BASIC-RUN-Command-and-ARGS-Functions#ARGS)**  - Return number of argument supplied to RUN statement.
  - **[ARGS$](BASIC-RUN-Command-and-ARGS-Functions#ARGS-1)** - Return specified argument supplied to RUN statement.
  - **[CALL](BASIC-CALL-Statement#CALL** - Execute a machine language routine.
  - **[DATE$](BASIC-DATE-and-TIME-Functions#DATE), [TIME$](BASIC-DATE-and-TIME-Functions#TIME), and [DATETIME$](BASIC-DATE-and-TIME-Functions#DATETIME)** - Return current date and or time
  - **[JOY()](BASIC-JOY-Function#joy) and [JOY$()](BASIC-JOY-Function#joy-1)** - Return game pad or Xbox controller status.
  - **[PAUSE](BASIC-PAUSE-Statement#PAUSE) and [PAUSE UNTIL](BASIC-PAUSE-Statement#PAUSE-UNTIL)** - Suspend program execution.
  - **[TIMER](BASIC-DATE-and-TIME-Functions#TIMER)** - Set, reset or query jiffy countdown timer.
