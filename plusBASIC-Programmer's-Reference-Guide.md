# plusBASIC Programmer's Reference Guide

## plusBASIC Programming Concepts

- **[Numeric and String Literals](BASIC-Numeric-and-String-Literals)**
- **[Variable and Arrays](BASIC-Variable-and-Arrays)**
- **[Line Numbers and Labels](Line-Numbers-and-Labels)**

## plusBASIC Operators
 - **[Arithmetic Operators](BASIC-Expressions-and-Operators#arithmetic-operators)** - `+` `-` `*` `/` `MOD` `^` 
 - **[Relational Operators](BASIC-Expressions-and-Operators#relational-operators)** - `=` `<>` `<` `>` `<=` `>=` 
 - **[Logical Operators](BASIC-Expressions-and-Operators#logical-operators)** - `NOT` `OR` `AND` `XOR`
 - **[String Operators](BASIC-Expressions-and-Operators#string-operators)** - `+` `%`  

## plusBASIC Statements and Functions

_**Note:**  This is a work in progress.  Please mind the dust while we flesh out these reference materials.

### Math Functions
 - **[ABS()](BASIC-Math-Functions#abs) and [SGN()](BASIC-Math-Functions#sgn)** - Return absolute value  and signum of argument.
 - **[INT()](BASIC-Math-Functions#int)** - Return expression rounded down to nearest integer.
 - **[RND()](BASIC-Math-Functions#rnd)** - Return new or previous psuedo-random number or seeds the random number generator.
 - **[SIN()](BASIC-Math-Functions#sin), [COS()](BASIC-Math-Functions#cos), [TAN()](BASIC-Math-Functions#tan), [ATN()](BASIC-Math-Functions#atn)** - Return sine, cosine, tangent, and arctangent of argument.
 - **[SQR()](BASIC-Math-Functions#sqr), [LOG()](BASIC-Math-Functions#log), and [EXP()](BASIC-Math-Functions#exp)** - Return square root, natural logarithm, and argument to the power of _e_.

### String Statements and Functions
 - **[LEFT$()](BASIC-String-Functions#left) and [RIGHT$()](BASIC-String-Functions#right)** - Return left and right sections of a string.
 - **[MID$()](BASIC-String-Functions#mid)** - Return or replace section of string
 - **[STRING$()](BASIC-String-Functions#string)** - Create string of repeated character.
 - **[PAD$()](BASIC-String-Functions#pad)** - Add characters to the left or right of a string.
 - **[TRIM$()](BASIC-String-Functions#trim), [TRIML$()](BASIC-String-Functions#triml), and [TRIML$()](BASIC-String-Functions#triml)** - Remove characters from one or both ends of a string.
 - **[FILEDIR$()](BASIC-Filespec-Functions#filedir), [FILEEXT$()](BASIC-Filespec-Functions#fileext), [TRIMDIR$()](BASIC-Filespec-Functions#trimdir) and [TRIMEXT$()](BASIC-Filespec-Functions#trimext)** - Extract and remove path or extension from filespec.
 - **[DEF BYTELIST](BASIC-Stringlist-Statements#def-bytelist)**, **[APPEND BYTELIST](BASIC-Stringlist-Statements#append-bytelist)**, **[DEF INTLIST](BASIC-Stringlist-Statements#def-intlist)**, and **[APPEND INTLIST](BASIC-Stringlist-Statements#append-intlist)** - Create or append to a binary string list of 8-bit or 16-bit values.

### Conversion Functions
 - **[ASC()](BASIC-Conversion-Functions#asc) and [CHR$()](BASIC-Conversion-Functions#asc)** - Convert string to and from numeric ASCII code.
 - **[BYTE()](BASIC-Conversion-Functions#byte)** - Convert character in string to signed byte.
 - **[HEX$()](BASIC-Conversion-Functions#hex), [ASC$()](BASIC-Conversion-Functions#asc-1) and [DEC()](BASIC-Conversion-Functions#asc-1)** - Convert byte, integer or ASCII string to and from hexadecimal string,
 - **[LWR()](BASIC-Conversion-Functions#lwr), [LWR$()](BASIC-Conversion-Functions#lwr-1), [UPR()](BASIC-Conversion-Functions#lwr), and [UPR$()](BASIC-Conversion-Functions#upr-1)** - Convert string or ASCII code to lowercase or uppercase.
 - **[STR$()](BASIC-Conversion-Functions#str) and [VAL()](BASIC-Conversion-Functions#val)** - Convert number to and from ASCII string.
 - **[WORD()](BASIC-Conversion-Functions#word), [WORD$()](BASIC-Conversion-Functions#word-1), and [INT()](BASIC-Conversion-Functions#int)** - Convert unsigned or unsigned integer to and from two character decimal string.

### Variable, Array, and Memory Statements and Functions
 - **[CLEAR](BASIC-Variable-and-Memory-Statements-and-Functions#clear)** - Clear BASIC workspace or array data.
 - **[COMPARE](BASIC-Variable-and-Memory-Statements-and-Functions#compare)** - Compare numeric arrays or sections of memory.
 - **[COPY](BASIC-Variable-and-Memory-Statements-and-Functions#copy)** - Copy bytes from one block of memory to another.
 - **[LEN()](BASIC-Variable-and-Memory-Statements-and-Functions#len)** - Return length of string or array.

### Flow Control Statements
 - **[FOR](BASIC-Loop-Control-Statements#for)** and **[NEXT](BASIC-Loop-Control-Statements#next)** - Initiate and iterate a _FOR_ loop.
 - **[REPEAT](BASIC-Loop-Control-Statements#repeat)**,  **[LOOP](BASIC-Loop-Control-Statements#loop)**,  **[UNTIL](BASIC-Loop-Control-Statements#until)**,  and **[END REPEAT](BASIC-Loop-Control-Statements#end-repeat)** - Initiate, iterate, and terminate a _REPEAT_ loop.

### Keyboard Statements and Functions
 - **[GETKEY](BASIC-KEY-Functions#getkey), [GETKEY$](BASIC-KEY-Functions#getkey-1)**, **[GETLWR](BASIC-KEY-Functions#getlwr), [GETLWR$](BASIC-KEY-Functions#getlwr-1), **[GETUPR](BASIC-KEY-Functions#getupr)**, and **[GETUPR$](BASIC-KEY-Functions#getupr-1)**** - Wait for keypress.
 - **[GETKEY()](BASIC-KEY-Functions#getkey)**, **[GETLWR()](BASIC-KEY-Functions#getlwr)**, and **[GETUPR()](BASIC-KEY-Functions#getupr)** - Wait for keypress and return position in string.
 - **[INKEY](BASIC-KEY-Functions#inkey)**, **[INKEY$](BASIC-KEY-Functions#inkey-1)**, **[LWRKEY](BASIC-KEY-Functions#lwrkey)**, **[LWRKEY$](BASIC-KEY-Functions#lwrkey-1)**, **[UPRKEY](BASIC-KEY-Functions#uprkey)**, and **[UPRKEY$](BASIC-KEY-Functions#uprkey-1)** - Return last keypress.
 - **[INKEY()](BASIC-KEY-Functions#inkey)**, **[LWRKEY()](BASIC-KEY-Functions#lwrkey)**, and **[UPRKEY()](BASIC-KEY-Functions#uprkey)** - Wait for keypress and return position in string.
 - **[KEY](BASIC-KEY-Functions#key)** and **[KEY()](BASIC-KEY-Functions#key)** - Check for keypress(es).

### Input/Output Statements
 - **[INPUT](BASIC-INPUT-statement#input)** - Prompt user and allow data entry from keyboard.
 - **[PRINT](BASIC-PRINT-Statements#print)** - Display data on screen.
 - **[LPRINT](BASIC-PRINT-Statements#print)** - Send data to printer.

### Filesystem Statements and Functions
 - **[CD](BASIC-Filesystem-Statements-and-Functions#cd) and [CD$](BASIC-Filesystem-Statements-and-Functions#cd-1)** - Change, display, or return current filesystem path.
 - **[DEL](BASIC-Filesystem-Statements-and-Functions#del)** - Delete file or directory.
 - **[DIR](BASIC-Filesystem-Statements-and-Functions#dir)** - Display directory contents.
 - **[MKDIR](BASIC-Filesystem-Statements-and-Functions#mkdir)** - Create new directory.

### File I/O Statements and Functions
 - **[LOAD](BASIC-LOAD-Statement)** - Load program or data from file.
 - **[SAVE and APPEND](BASIC-SAVE-and-APPEND-Statements)** - Save program or data or append data to file.
 - **[OUTPUT#](BASIC-File-IO-Statements-and-Functions#output)** - Write data to file.

### Character Set Statements and Functions
 - **[LOAD CHRSET](BASIC-CHRSET-and-CHRDEF-Statements#load-chrset)** and **[SAVE CHRSET](BASIC-CHRSET-and-CHRDEF-Statements#save-chrset)** - Load character set from and save character set to file.
 - **[USE CHRSET](BASIC-CHRSET-and-CHRDEF-Statements#use-chrset)** and **[GETCHRSET](BASIC-CHRSET-and-CHRDEF-Statements#getchrset)** - Select character set and return selected character set.
 - **[STASH CHRSET](BASIC-CHRSET-and-CHRDEF-Statements#stash-chrset)**, **[RESTORE CHRSET](BASIC-CHRSET-and-CHRDEF-Statements#restore-chrset)**, and **[SWAP CHRSET](BASIC-CHRSET-and-CHRDEF-Statements#swap-chrset)** - Select character set and return selected character set.
 - **[SET CHRDEF](BASIC-CHRSET-and-CHRDEF-Statements#set-chrdef)**, **[RESET CHRDEF](BASIC-CHRSET-and-CHRDEF-Statements#reset-chrdef)**, and **[GETCHRDEF](BASIC-CHRSET-and-CHRDEF-Statements#getchrdef)** - Set character definition, restore character definition,  and return current character definition.

### Palette Statements and Functions
 - **[DEF RGBLIST](BASIC-Palette-Statements-and-Functions#def-rgblist)** and **[APPEND RGBLIST](BASIC-Palette-Statements-and-Functions#append-rgblist)** - Create and append to a binary string list of RGB values.
 - **[LOAD PALETTE](BASIC-Palette-Statements-and-Functions#load-palette) and [SAVE PALETTE](BASIC-Palette-Statements-and-Functions#save-palette)** - Load or save palette from or to file. 
 - **[SET PALETTE](BASIC-Palette-Statements-and-Functions#set-palette) and [RESET PALETTE](BASIC-Palette-Statements-and-Functions#reset-palette)** - Set  or reset palette RGB values.
 - **[GETPALETTE$()](BASIC-Palette-Statements-and-Functions#set-palette)** - Return palette RGB values.
 - **[RGB()](BASIC-Palette-Statements-and-Functions#rgb)** and **[RGB$()](BASIC-Palette-Statements-and-Functions#rgb-1)** - Convert an RGB triplet or string an integer RGB value.
 - **[RGBR()](BASIC-Palette-Statements-and-Functions#rgbr)**, **[RGBG()](BASIC-Palette-Statements-and-Functions#rgbg)**, and **[RGBB()](BASIC-Palette-Statements-and-Functions#rgbb)** - Extract red, green, and blue component of RGB value.
 - **[RGBDEC$()](BASIC-Palette-Statements-and-Functions#rgbdec)** and **[RGBHEX$()](BASIC-Palette-Statements-and-Functions#rgbhex)** - Convert an integer RGB value to a string of decimal or hexadecimal red, green, and blue values.

### Text Screen Statements and Functions
 - **[COPY](BASIC-Screen-IO-Statements-and-Functions#copy)** - Copy text screen to serial printer or to and from paged memory.
 - **[LOAD SCREEN](BASIC-Screen-IO-Statements-and-Functions#load-screen) and [SAVE SCREEN](BASIC-Screen-IO-Statements-and-Functions#save-screen)** - Load or save text screen contents from or to file. 
 - **[LOCATE](BASIC-Text-Cursor-Statements-and-Functions#locate), [CURSOROFFSET](BASIC-Text-Cursor-Statements-and-Functions#cursoroffset), [CURSORX](BASIC-Text-Cursor-Statements-and-Functions#cursorx), and [CURSORY](BASIC-Text-Cursor-Statements-and-Functions#cursory)** - Set or return cursor location.
 - **[RECT](BASIC-Screen-Draw-Statements-and-Functions#rect)** - Draw rectangle on text screen.
 - **[SET BORDER](BASIC-Screen-Statements-and-Functions#set-color) and [RESET BORDER](BASIC-Screen-Statements-and-Functions#reset-border)** - Set or reset border character and colors.
 - **[GETBORDERCHR](BASIC-Screen-Statements-and-Functions#getborderchr), [GETBORDERCHR$](BASIC-Screen-Statements-and-Functions#getborderchr-1), 
[GETBORDERCOLOR](BASIC-Screen-Statements-and-Functions#getbordercolor), and [GETBORDERCOLOR$](BASIC-Screen-Statements-and-Functions#getbordercolor-1)** - 
Get current border character or colors.
 - **[SET COLOR](BASIC-Screen-Statements-and-Functions#set-color) and [GETCOLOR](BASIC-Screen-Statements-and-Functions#getcolor)** - Set or get default screen printing colors.
 - **[SET CURSOR](BASIC-Text-Cursor-Statements-and-Functions#set-cursor) and [CLEAR CURSOR](BASIC-Text-Cursor-Statements-and-Functions#clear-cursor)** - Enable or disable display of cursor on screen or temporarily hide the cursor.

### Bitmap Graphics Statements and Functions
 - **[COLOR](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-Bitmap-Statements-and-Functions#color)** - Set bitmap screen drawing colors.
 - **[LOAD BITMAP](BASIC-BITMAP-File-Statements#load-bitmap), [LOAD COLORMAP](BASIC-BITMAP-File-Statements#load-colormap), [SAVE BITMAP](BASIC-BITMAP-File-Statements#save-bitmap), and [SAVE COLORMAP](BASIC-BITMAP-File-Statements#save-colormap)** - Load or save bitmap data.
 - **[PSET](BASIC-Bloxel-and-Pixel-Functions#pset)**, **[PRESET](BASIC-Bloxel-and-Pixel-Functions#preset)**, and **[POINT](BASIC-Bloxel-and-Pixel-Functions#point)** - Draw, erase, and return status of bloxel or pixel.
 - **[LINE](BASIC-Bloxel-and-Pixel-Functions#line)** - Draw line of bloxels or pixels.

### Sprite and Tilemap Statements and Functions
 - **[SET TILE](BASIC-Tile-Statements-and-Functions#set-tile) and [GETTILE$](BASIC-Tile-Statements-and-Functions#gettile)** - Write and read tile definition to and from Video RAM.
 - **[LOAD TILESET](BASIC-Tile-File-Statements#load-tileset), and [SAVE TILESET](BASIC-Tile-File-Statements#save-tileset)** - Load or save tilemap from or to file. 
 - **[DEF ATTRLIST](BASIC-Sprite-Statements-and-Functions#def-attrlist), [DEF PALETTELIST](BASIC-Sprite-Statements-and-Functions#def-palettelist) and [DEF TILELIST](BASIC-Sprite-Statements-and-Functions#def-tilelist)** - Create a binary string list of spritle/tile attributes, palette numbers, or tile indexes.
 - **[APPEND ATTRLIST](BASIC-Sprite-Statements-and-Functions#append-attrlist), [APPEND PALETTELIST](BASIC-Sprite-Statements-and-Functions#append-palettelist) and [APPEND TILELIST](BASIC-Sprite-Statements-and-Functions#append-tilelist)** - Append to a binary string list of spritle/tile attributes, palette numbers, or tile indexes.
 - **[DEF SPRITE](BASIC-Sprite-Statements-and-Functions#def-sprite)** and **[APPEND SPRITE](BASIC-Sprite-Statements-and-Functions#append-sprite)** - Create and append to sprite definition.
 - **[SET SPRITE](BASIC-Sprite-Statements-and-Functions#set-sprite)** and **[GETSPRITE$](BASIC-Sprite-Statements-and-Functions#getsprite)** - Set and return sprite properties.
 - **[LOAD TILEMAP](BASIC-Tile-File-Statements#load-tilemap), and [SAVE TILEMAP](BASIC-Tile-File-Statements#save-tilemap)** - Load or save tilemap definitions from file. 
 - **[FILL TILEMAP](BASIC-FILL-TILEMAP-Statement)** - Fill tilemap with specified tile, attributes and palette.
 - **[GET TILEMAP](BASIC-GET-TILEMAP-Statement) and [PUT TILEMAP](BASIC-PUT-TILEMAP-Statement)** - Copy clip from array or string variable from and to tilemap.
 - **[SET TILEMAP](BASIC-Tilemap-Statements-and-Functions#set-tilemap) and TILEMAP()** - Set and return tilemap cell contents.
 - **[SET TILEMAP OFFSET](BASIC-Tilemap-Statements-and-Functions#set-tilemap-offset), TILEMAPX, and TILEMAPY** - Set and return tilemap scroll position.
 - **TILEOFFSET and TILEOFFSET()** - Return first available tile index.

### Sound and Music Statements
 - **[LOAD SAMPLE](BASIC-SAMPLE-Statements#load-sample)** and **[PLAY SAMPLE](BASIC-SAMPLE-Statements#play-sample)** - Load and play digitized sound files.
 - **[LOAD TRACK](BASIC-TRACK-Statements#load-track)**, **[PLAY TRACK](BASIC-TRACK-Statements#play-track)**, **[LOOP TRACK](BASIC-TRACK-Statements#loop-track)**, **[PAUSE TRACK](BASIC-PAUSE-Statements#pause-track)**, **[RESUME TRACK](BASIC-TRACK-Statements#resume-track)**, and **[STOP TRACK](BASIC-TRACK-Statements#stop-track)** - Load and play/pause/resume/stop music tracker file.
 - **[SET TRACK FAST](BASIC-TRACK-Statements#set-track-fast)**, **[SET TRACK SPEED](BASIC-TRACK-Statements#set-track-speed)**, **[TRACKFAST](BASIC-TRACK-Statements#trackfast)**, and **[TRACKSPEED](BASIC-TRACK-Statements#trackspeed)** - Set and return track play speed.
 - **[SET TRACK LOOP](BASIC-TRACK-Statements#set-track-loop)**, **[TRACKLOOP](BASIC-TRACK-Statements#trackloop)**, and **[TRACKSTATUS](BASIC-TRACK-Statements#trackstatus)** - Set and return track player status.

### System Statements and Functions
  - **[RUN](BASIC-RUN-Command-and-ARGS-Functions#run)** - Execute a program in memory or load and execute a program file.
  - **[ARGS](BASIC-RUN-Command-and-ARGS-Functions#args)** and **[ARGS$()](BASIC-RUN-Command-and-ARGS-Functions#args-1)** - Return number of arguments and specified argument supplied to RUN statement.
  - **[CALL](BASIC-CALL-Statement#call)** - Execute a machine language routine.
  - **[DATE$](BASIC-DATE-and-TIME-Functions#date)**, **[TIME$](BASIC-DATE-and-TIME-Functions#time)**, and **[DATETIME$](BASIC-DATE-and-TIME-Functions#datetime)** - Return current date and or time
  - **[JOY()](BASIC-JOY-Function#joy)** and **[JOY$()](BASIC-JOY-Function#joy-1)** - Return game pad and Xbox controller status.
  - **[MOUSEX](BASIC-MOUSE-Functions#mousex)**,  **[MOUSEY](BASIC-MOUSE-Functions#mousey)**,  **[MOUSEB](BASIC-MOUSE-Functions#mouseb)**, and  **[MOUSEW](BASIC-MOUSE-Functions#mousew)** - Return mouse position, button status, and wheel movement.
  - **[PAUSE](BASIC-System-Statements-and-Functions#pause)** and **[PAUSE UNTIL](BASIC-System-Statements-and-Functions#pause-until)** - Suspend program execution.
  - **[TIMER](BASIC-DATE-and-TIME-Functions#timer)** - Set, reset or query jiffy countdown timer.
