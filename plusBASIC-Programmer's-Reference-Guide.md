# plusBASIC Programmer's Reference Guide

## plusBASIC Programming Concepts

- **[Numeric and String Literals](BASIC-Numeric-and-String-Literals)**
- **[Variable and Arrays](BASIC-Variable-and-Arrays)**
- **[Line Numbers and Labels](Line-Numbers-and-Labels)**

## plusBASIC Operators
 - **[Arithmetic Operators](BASIC-Expressions-and-Operators#arithmetic-operators)** - '+' '-' '*' '/' 'MOD' '^' 
 - **[Relational Operators](BASIC-Expressions-and-Operators#relational-operators)** - '=' '<>' '<' '>' '<=' '>=' 
 - **[Logical Operators](BASIC-Expressions-and-Operators#logical-operators)** - 'NOT' 'OR' 'AND' 'XOR'
 - **[String Operators](BASIC-Expressions-and-Operators#string-operations)** - '+' '%'  

## plusBASIC Statements and Functions ##

Note:  This is a work in progress.  Please mind the dust while we flesh out these reference materials.

**See also: [plusBASIC Programmer's Reference Guide - Table of Contents](https://github.com/fvdhoef/aquarius-plus/wiki/plusBASIC-Programmer's-Reference-TOC)**

:warning: denotes functions and statements that require detailed documentation created.

:orange_circle: marks functions and statements that have had stubs created, but requires documentation.

:green_circle: entry migrated to [Table of Contents](https://github.com/fvdhoef/aquarius-plus/wiki/plusBASIC-Programmer's-Reference-TOC)

:x: denotes functions and statements that have not yet been implemented.  
***PLEASE NOTE THESE HAVE BEEN MOVED TO THE END OF THE LIST***

 - :green_circle: **[ABS()](BASIC-Math-Functions#abs)** - Return absolute value of expression.
 - **[AND](BASIC-AND-Operator)** - Bitwise AND _or_ logical AND operator.
 - **[APPEND](BASIC-SAVE-and-APPEND-Statements)** - Append memory or string to a file.
 - **[ARGS](BASIC-ARGS-Statements-and-Functions#args)** - Get the number of arguments to RUN or GOSUB.
 - **[ARGS](BASIC-ARGS-Statements-and-Functions#args-1)** - Pass arguments to RUN or GOSUB.
 - **[ARGS$()](BASIC-ARGS-Statements-and-Functions#args-2)** - Get argument string at index.
 - :green_circle: **[ASC()](BASIC-Conversion-Functions#ASC)** - Convert string to ASCII code.
 - :green_circle: **[ASC$()](BASIC-Conversion-Functions#ASC-1)** - Convert hex_string to an ASCII string.
 - :green_circle: **[ATN()](BASIC-Math-Functions#ATN)** - Return arctangent of argument.
 - :warning: **BIT** - Return status of bit in integer.
 - **[BYTE()](BASIC-Conversion-Functions#BYTE)** - Convert character in string to signed byte.
 - **[CALL](BASIC-CALL-Statement)** - Execute machine language routine at address, optionally passing arguments into the associated registers.
 - :green_circle: **[CD](BASIC-CD-Statement#cd)** - Change directory, or display current directory.
 - :green_circle: **[CD$](BASIC-CD-Statement#cd-1)** - Return a string containing the current directory.
 - :green_circle: **[CHR$()](BASIC-CHR$-Function)** - Convert ASCII value to string.
 - :green_circle: **[CLEAR](BASIC-CLEAR-Statement)** - Clear BASIC workspace or array data.
 - :warning: **CLEAR BITMAP** - Clear bloxel or bitmap screens.
 - :warning: **CLEAR CURSOR** - Temporarily remove cursor from screen.
 - **[CLOAD](BASIC-CLOAD-Statement) and CSAVE** - Load, verify or save program or load array data from or to cassette.
 - :orange_circle: **[CLS](BASIC-Screen-Statements-and-Functions)** - Clear the text screen.
 - **[COLOR](BASIC-COLOR-Statement-and-Function)** - Set or return default bitmap colors.
 - **[COMPARE()](BASIC-COMPARE-Function)** - Compare numeric arrays or blocks of memory.
 - **[CONT](BASIC-Flow-Control-Statements#cont)** - Resume program execution after STOP, Ctrl-C/Escape, or error.
 - :green_circle: **[COPY](BASIC-COPY-Statement)** - Copy text screen to serial printer or memory, or bytes from one block of memory to another.
 - **[COS()](BASIC-Math-Functions#cos)** - Return cosine of argument.
 - **[DATA](BASIC-Data-Statement)** - Define data for `READ` statement.
 - **[DATE$](BASIC-DATE-and-TIME-Functions)** - Return the current date or date.
 - **[DATETIME$](BASIC-DATE-and-TIME-Functions)** - Return the current date and time.
 - **[DEF ATTRLIST](BASIC-DEF-ATTRLIST-Statement)** - Create a string list of sprite and/or tile attributes.
 - :warning: **DEF FN** - Define user-defined function.
 - :warning: **DEF INTLIST** - Create a string list of integers.
 - **[DEF PALETTELIST](BASIC-DEF-PALETTELIST-Statement)** - Create a string list of palette numbers.
 - **[DEF RGBLIST](BASIC-DEF-RGBLIST-Statement)** - Create a string list of RGB values.
 - **[DEF SPRITE](BASIC-DEF-SPRITE-Statement)** - Create a sprite definition.
 - **[DEF TILELIST](BASIC-DEF-TILELIST-Statement)** - Create a string list of palatte indexes.
 - :orange_circle: **[DEF USR and DEF USRINT](BASIC-System-Statements-and-Functions)** - Set USR() and user interrupt routine addresses.
 - **[DIM](BASIC-DIM-Statement)** - Create and allocates one or more arrays.
 - :green_circle: **[DIR](BASIC-DIR-Statement)** - Display disk directory.
 - **[END](BASIC-Flow-Control-Statements#end)** - Terminate program execution.
 - :warning: **ERASE** - Remove array from memory.
 - :warning: **EVAL()** - Evaluate expression in string.
 - :green_circle: **[EXP()](BASIC-Math-Functions#exp)** - Return argument to the power of mathematical constant _e_.
 - :warning: **FILEDIR$() and FILEEXT$()** - Extract path or extension from filespec.
 - :warning: **FILL BYTE** - Fill block of memory with byte.
 - :warning: **FILL WORD** - Fill block of memory with two-byte integer.
 - :warning: **FILL COLORMAP** - Fill color map with specified bytes.
 - :warning: **FILL SCREEN** - Fill screen with character and/or colors.
 - **[FILL TILEMAP](BASIC-FILL-TILEMAP-Statement)** - Fill tilemap with specified tile, attributes and palette.
 - **[FOR ... TO ... STEP](BASIC-Flow-Control-Statements#for--to--step--next)** and **[NEXT](BASIC-Flow-Control-Statements#next)** - Initiate, iterate, and end a _FOR_ loop.
 - :warning: **[FRE()](BASIC-FRE-Function)** - Return amount of unused variable and array or string space (after forcing garage collection).
 - **[GET SCREEN](BASIC-GET-SCREEN-Statement)** - Copy text screen to array of string variable.
 - **[GET TILEMAP](BASIC-GET-TILEMAP-Statement)** - Copy tilemap clip to array or string variable.
 - **[GETARGS](BASIC-ARGS-Statements-and-Functions#getargs)** - Parses arguments passed into subroutine.
 - **[GETKEY and GETKEY$](BASIC-KEY-Functions#GETKEY)** - Wait for key and return as ASCII code or string.
 - **[GETPALETTE$](BASIC-GETPALETTE$-Function)** - Return palette content.
 - :orange_circle: **[GETSPEED](BASIC-System-Statements-and-Functions#GETSPEED)** - Return turbo mode status.
 - **[GETSPRITE$](BASIC-GETSPRITE$-Function)** - Return sprite attributes. 
 - **[GETTILE$](BASIC-GETTILE$-Function)** - Return tile data.
 - **[GOSUB](BASIC-Flow-Control-Statements#gosub) and [RETURN](BASIC-Flow-Control-Statements#return)** - Execute subroutine.
 - **[GOTO](BASIC-Flow-Control-Statements#goto)** - Branch to line or label.
 - **[HEX$()](BASIC-HEX-Function)** and **DEC()** - Convert byte, integer or ASCII string into hexadecimal string or hexadecimal string into integer,
 - **[IF ... THEN](BASIC-Flow-Control-Statements#if--then-)** - Branch to line or execute statements if expression evaluates to true.
 - **[IN()](BASIC-IN-Function)** and **[OUT](BASIC-OUT-Statement)** - Read or write one or more bytes from or to one or more Z80 ports.
 - :warning: **INDEX(), INMEM(), and INSTR()** - Search for string in array, memory, or string.
 - :warning: **INKEY and INKEY$** - Return most recently pressed key as integer or string.
 - **[INPUT](BASIC-INPUT-Statement)** - Prompt for keyboard input and assigns entries to variables.
 - :green_circle: **[INT()](BASIC-Math-Functions#INT)** - Return expression rounded down to nearest integer.
 - :warning: **JOIN** - Join strings into a string array.
 - **[JOY()](BASIC-JOY-Function)** - Read one or both game controllers.
 - :orange_circle: **[JOY$()](BASIC-JOY-Function)** - Read X-box controller.
 - **[KEY()](BASIC-KEY-Functions#KEY)** - Check if key is currently pressed.
 - :green_circle: **[LEFT$()](BASIC-String-Functions#LEFT)** - Return or replace substring.
 - :green_circle: **[LEN()](BASIC-LEN-Function)** - Return length of string.
 - **[LET](BASIC-LET-Statement)** - Define and assigns value to variable.
 - **[LIST](BASIC-LIST-Statements-and-Functions#LIST)** - Print program lines to screen.
 - :orange_circle: **[LIST$()](BASIC-LIST-Statements-and-Functions#LIST-1)** - Detokenize program line.
 - :orange_circle: **[LLIST](BASIC-LIST-Statements-and-Functions#LLIST)** - Print program lines to printer.
 - **[LOAD](BASIC-LOAD-Statement)** - Load BASIC program, binary file, or array data into memory.
 - **[LOAD BITMAP](BASIC-LOAD-Statement#load-bitmap)** - Loads bitmap file into Video RAM.
 - :warning: **LOAD CHRSET** - Load character RAM from file.
 - :warning: **LOAD DIR** - Load disk directory into string array.
 - **[LOAD FNKEYS](BASIC-LOAD-FNKEYS-Statement)** - Load function key definitions from file.
 - **[LOAD PALETTE](BASIC-LOAD-PALETTE-Statement)** - Load file data ino palette.
 - :warning: **LOAD TRACK** - Load tracker file into PT player buffer.
 - :warning: **LOAD SCREEN** - Load text screen, character matrix, or color matrix from file.
 - :warning: **LOAD TILEMAP** - Loads timemap file into RAM.
 - **[LOCATE](BASIC-LOCATE-Statement)** - Move text cursor to specified position.
 - :green_circle: **[LOG()](BASIC-Math-Functions#log)** - Return natural logarithm of argument.
 - :warning: **LOOP TRACK** - Play specified or previously loaded track repeatedly.
 - :warning: **LPOS** - Return current column position of printer.
 - :green_circle: **[MID$()](BASIC-String-Functions#MID)** - Return or replace substring.
 - :warning: **MKDIR** - Create directory.
 - **[MOUSEX](BASIC-MOUSE-Functions#MOUSEX), [MOUSEY](BASIC-MOUSE-Functions#MOUSEY), [MOUSEB](BASIC-MOUSE-Functions#MOUSEB), and [MOUSEW](BASIC-MOUSE-Functions#MOUSEW)** - Return mouse x-position, y-position, button status, and wheel delta.
 - **[NEW](BASIC-NEW-Command)** - Delete program and clears all variables.
 - **[NEXT](BASIC-Flow-Control-Statements#next)** - Iterate the next increment for the matching FOR statement.
 - **[NOT](BASIC-NOT-Operator)** - Bitwise NOT _or_ logical NOT operator.
 - **[ON GOSUB, ON GOTO, and ON ERROR](BASIC-ON-Statement)** - Branch to line or subroutine specified by expression or error condition.
 - **[OR](BASIC-OR-Operator)** - Bitwise OR _or_ logical OR operator.
 - **[PAD$()](BASIC-PAD-Function)** - Return padded string.
 - **[PAUSE](BASIC-PAUSE-Statement)** - Halt program execution until key is pressed.
 - :warning: **PAUSE TRACK** - Pause currently playing track.
 - **[PEEK()](BASIC-PEEK-and-DEEK-Functions#peek), [PEEK$()](BASIC-PEEK-and-DEEK-Functions#peek-1), and [DEEK()](BASIC-PEEK-and-DEEK-Functions#deek)** - Read byte, string, or word from memory.
 - :orange_circle: **[PEEKSCREEN()](BASIC-PEEK-and-DEEK-Functions#peekscceen), [PEEKSCREEN$()](BASIC-PEEK-and-DEEK-Functions#peekscreen-1), [PEEKCOLOR()](BASIC-PEEK-and-DEEK-Functions#peekcolor), and [PEEKCOLOR$()](BASIC-PEEK-and-DEEK-Functions#peekcolor-1)** - Read byte or string from screen or color RAM.
 - **[PLAY TRACK](BASIC-TRACK-Statements#PLAY-TRACK)** - Play music track.
 - **[PLAY SAMPLE](BASIC-PLAY-SAMPLE-Statement)** - Play digitized sound.
 - **[POKE](BASIC-POKE-and-DOKE-Statements#poke) and [DOKE](BASIC-POKE-and-DOKE-Statements#doke)** - Write byte, integer, or string to memory.
 - **[POKE COLOR](BASIC-POKE-SCREEN-and-POKE-COLOR-Statements#poke-color)** - Write byte or string to color RAM.
 - **[POKE SCREEN](BASIC-POKE-SCREEN-and-POKE-COLOR-Statements#poke-screen)** - Write byte or string to screen RAM.
 - **[POS()](BASIC-POS-Function)** - Return current cursor column.
 - :orange_circle: **[POSX](BASIC-Bloxel-and-Pixel-Functions#POSX) and [POSY](BASIC-Bloxel-and-Pixel-Functions#POSY)** - Return last draw position. 
 - **[PSET](BASIC-Bloxel-and-Pixel-Functions#PSET), [PRESET](BASIC-Bloxel-and-Pixel-Functions#PRESET), and [POINT](BASIC-Bloxel-and-Pixel-Functions#POINT)** - Draw, erase, or return status of bloxel or pixel.
 - **[PRINT](BASIC-PRINT-Statements#PRINT) and [LPRINT](BASIC-PRINT-Statements#LPRINT)** - Print text to screen or printer.
 - :warning: **PSG** - Write bytes to PSG register
 - :warning: **TRACKFAST, TRACKLOOP and TRACKSTATUS** - Return track player loop flag and play/pause status.
 - **[PUT SCREEN](BASIC-PUT-SCREEN-Statement)** - Copy clip from array or string variable to text screen.
 - **[PUT TILEMAP](BASIC-PUT-TILEMAP-Statement)** - Copy clip from array or string variable to tilemap.
 - **[READ](BASIC-READ-Statement)** - Read values from data statements into variables.
 - **[REM](BASIC-REM-Statement)** - Denotes comment.
 - :warning: **RENAME** - Rename file or directory
 - :warning: **RESET** - Set all array elements to 0 or empty string and collect garbage if string array.
 - :warning: **RESET PALETTE** - Reset palette to default RGB values.
 - :warning: **RESET SCREEN** - Reset current text screen to default settings.
 - **[RESTORE](BASIC-RESTORE-Statement)** - Reset READ/DATA pointer to beginning of program or specified line.
 - **RESUME** - Clear error condition and continues program execution at specified line
 - **RESUME TRACK** - Resume playing paused track.
 - **[RGB()](BASIC-RGB-Functions#RGB) and [RGB$()](BASIC-RGB-Functions#RGB-1)** - Return integer or string representing a single palette entry.
 - **[RIGHT$()](BASIC-String-Functions#RIGHT)** - Return or replace substring.
 - :green_circle: **[RND()](BASIC-Math-Functions#RND)** - Return new or previous psuedo-random number or seeds the random number generator.
 - **[RUN](BASIC-RUN-Command)** - Execute current basic program or load and execute program, cartridge image, or FPGA core.
 - **[SAVE](BASIC-SAVE-and-APPEND-Statements)** - Write BASIC program, memory, or array data to file.
 - :warning: **SAVE BITMAP** - Save bitmap screen data from Video RAM to file.
 - :warning: **SAVE FNKEYS _filespec_** - Save function key definitions to file.
 - **[SAVE PALETTE](BASIC-SAVE-PALETTE-Statement)** - Save palette contents to file.
 - **[SAVE SCREEN](BASIC-SAVE-and-APPEND-Statements)** - Save text screen to file.
 - :warning: **SAVE TILEMAP** - Save tilemap to file.  
 - **[SCREEN](BASIC-Screen-Statements-and-Functions)** - Set screen mode.
 - :warning: **SET CHRDEF and GETCHRDEF()** - Redifine character or get character definition.
 - **[SET COLOR](BASIC-SET-COLOR-Statement)** - Enable or disable color printing mode
 - **[SET FNKEY](BASIC-SET-FNKEY-Statement)** - Set auto-typed text when function key is pressed.
 - **SET KEY** - Set alternate keyboard port mode.
 - **[SET PALETTE](BASIC-SET-PALETTE-Statement)** - Set palette entries.
 - :warning: **SET TRACK** - Set track player options.
 - **[SET SAVE](BASIC-SET-SAVE-Statement)** - Enable or disable forced saving of BASIC programs in ASCII format.
 - :orange_circle: **[SET SPEED](BASIC-System-Statements-and-Functions#SET-SPEED) and [SET FAST](BASIC-System-Statements-and-Functions#SET-FAST)** - Enable or disables turbo mode.
 - **[SET SPRITE](BASIC-SETSPRITE-Statement)** - Set sprite properties.
 - **[SET TILE](BASIC-SET-TILE-Statement)** - Write tile definition video RAM.
 - **[SET TILEMAP and SET TILEMAP OFFSET](BASIC-SET-TILEMAP-Statement)** - Set tilemap cell attributes or scroll tilemap.
 - :orange_circle: **[SET USRINT](BASIC-System-Statements-and-Functions#SET-USRINT)** -Enable or disable and user interrupt routine addresses.
 - :green_circle: **[SGN()](BASIC-Math-Functions#sgn)** - Return signum of expression.
 - :green_circle: **[SIN()](BASIC-Math-Functions#sin)** - Return sine of argument.
 - :warning: **SOUND ()** - Generate a tone through the television speaker.
 - **[SPC()](BASIC-SPC-Function)** - Output a number of space characters.
 - :warning: **SPLIT** - Split delimited string into string array elements..
 - :green_circle: **[SQR()](BASIC-Math-Functions#sqr)** - Return square root of argument.
 - :warning: **STASH SCREEN, RESTORE SCREEN, and SWAP SCREEN** - Copy current text screen to or from or swap with respective screen buffer.
 - **[STOP](BASIC-Flow-Control-Statements#stop)** - Interrupt program execution.
 - :warning: **STOP TRACK** - Stop currently playing track.
 - :green_circle: **[STR$()](BASIC-Conversion-Functions#STR)** - Convert floating point number to ASCII string.
 - :green_circle: **[STRING$()](BASIC-STRING-Function)** - Create string of repeated character.
 - :warning: **STRPTR()** - Return address of text for string variable.
 - :warning: **SWAP VARS** - Swap contents of two variables.
 - **[TAB()](BASIC-TAB-Function)** - Moves cursor to a relative position on screen.
 - :green_circle: **[TAN()](BASIC-Math-Functions#tan)** - Return tangent of argument in radians.
 - :orange_circle: **[TILEMAP(), TILEMAPX TILEMAPY, TILEOFFSET, and TILEOFFSET](BASIC-TILEMAP-Functions)** - Return tilemap cell properties, X-offset or Y-offset of tilemap, or first available tile.
 - **[TIME$](BASIC-DATE-and-TIME-Functions)** - Return the current time.
 - **[TIMER](BASIC-TIMER-Function)** - Set and start jiffy timer or return timer count.
 - :warning: **TRIM$(), TRIML$(), and TRIMR$()** - Remove characters from left, right, or both ends of string.
 - :warning: **TRIMDIR$() and TRIMEXT$()** - Remove path or extension from filespec.
 - :warning: **TRON and TROFF** - Enable or disable line number tracing.
 - **[USE CHRSET, GETCHRSET, LOAD CHRSET, and SAVE CHRSET](BASIC-CHRSET-and-CHRDEF-Statements)** - Load character, acivate and query current character set.
 - **[USR()](BASIC-USR-Function)** - Call user-defined machine language routine passing argument and returning result.
 - :green_circle: **[VAL()](BASIC-Conversion-Functions#VAL)** - Convert ASCII string to floating point number.
 - :warning: **VARPTR()** - Return address of variable, array element, or array
 - :warning: **VER() and VER$()** - Return System or plusBASIC version as integer or printable string.

---
 - :x: **CIRCLE** - _Not implemented_
 - :x: **CLOSE** - _Not implemented_
 - :x: **DEF USR** - _Not implemented_
 - :x: **EDIT** - _Not implemented_
 - :x: **FILL BITMAP** - _Syntax changing soon_
 - :x: **LINE** - _Not implemented_
 - :x: **LINEH** - _Not implemented_
 - :x: **LINEV** - _Not implemented_
 - :x: **MENU** - _Not implemented_
 - :x: **OPEN** - _Not implemented_
 - :x: **RESTORE BITMAP|TILEMAP|PALETTE _palette_{,...}** - _Not implemented_
 - :x: **STASH BITMAP|TILEMAP|PALETTE _palette_{,...}** - _Not implemented_
 - :x: **SWAP BITMAP|TILEMAP** - _Not implemented_
 - :x: **WRITE** - _Not implemented_
