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

:x: denotes functions and statements that have not yet been implemented.  
***PLEASE NOTE THESE HAVE BEEN MOVED TO THE END OF THE LIST***

:warning: denotes functions and statements that require detailed documentation created.

Note:  This is a work in progress.  Please mind the dust while we flesh out these reference materials.

 - **[ABS()](BASIC-Math-Functions#abs)** - Return absolute value of expression.
 - **[ARGS](BASIC-ARGS-Statements-and-Functions)**, **[ARGS$()](BASIC-ARGS-Statements-and-Functions)**, and **[GET ARGS](BASIC-ARGS-Statements-and-Functions)** - Pass arguments into RUN or GOSUB.
 - **[ASC()](BASIC‐ASC‐Function)** and **[ASC$()](BASIC‐ASC$‐Function)** - Convert string to ASCII code or Convert hex_string to an ASCII string.
 - **[ATN()](BASIC-Math-Functions#atn)** - Return arctangent of argument.
 - **[CALL](BASIC-CALL-Statement)** - Execute machine language routine at address, optionally passing arguments into the associated registers.
 - **[CD](BASIC-CD-Statement#cd) and [CD$](BASIC-CD-Statement#cd-1)** - Set or display, and return current directory.
 - **[CHR$()](BASIC-CHR$-Function)** - Convert ASCII value to string.
 - **[CLEAR](BASIC-CLEAR-Statement)** - Clear BASIC workspace or array data.
 - :warning: **CLEAR BITMAP** - Clear bloxel or bitmap screens.
 - **[CLOAD](BASIC-CLOAD-Statement) and CSAVE** - Load, verify or save program or load array data from or to cassette.
 - **[CLS](BASIC-CLS-Statement)** - Clear the text screen.
 - **[COLOR](BASIC-COLOR-Statement-and-Function)** - Set or return default bitmap colors.
 - **[COMPARE()](BASIC-COMPARE-Function)** - Compare numeric arrays or blocks of memory.
 - **[CONT](BASIC-Flow-Control-Commands#cont)** - Resume program execution after STOP, Ctrl-C/Escape, or error.
 - **[COPY](BASIC-COPY-Statement)** - Copy text screen to serial printer or bytes from one block of memory to another.
 - **[COS()](BASIC-Math-Functions#cos)** - Return cosine of argument.
 - **[DATA](BASIC-Data-Statement)** - Define data for `READ` statement.
 - **[DATE$ and DATETIME$](BASIC-DATE-and-TIME-Functions)** - Return the current date or date and time
 - **[DEF ATTRLIST](BASIC-DEF-ATTRLIST-Statement)** - Create a string list of sprite and/or tile attributes.
 - :warning: **DEF FN** - Define user-defined function.
 - :warning: **DEF INTLIST** - Create a string list of integers.
 - **[DEF PALETTELIST](BASIC-DEF-PALETTELIST-Statement)** - Create a string list of palette numbers.
 - **[DEF RGBLIST](BASIC-DEF-RGBLIST-Statement)** - Create a string list of RGB values.
 - **[DEF SPRITE](BASIC-DEF-SPRITE-Statement)** - Create a sprite definition.
 - **[DEF TILELIST](BASIC-DEF-TILELIST-Statement)** - Create a string list of palatte indexes.
 - **[DIM](BASIC-DIM-Statement)** - Create and allocates one or more arrays.
 - **[DIR](BASIC-DIR-Statement)** - Display disk directory.
 - **[END](BASIC-Flow-Control-Commands#end)** - Terminate program execution.
 - :warning: **ERASE** - Remove array from memory.
 - :warning: **EVAL()** - Evaluate expression in string.
 - **[EXP()](BASIC-Math-Functions#exp)** - Return argument to the power of mathematical constant _e_.
 - :warning: **FILEDIR$() and FILEEXT$()** - Extract path or extension from filespec.
 - :warning: **FILL** - Fill block of memory.
 - :warning: **FILL BITMAP** - Fill bitmap screen with specified color(s).
 - :warning: **FILL SCREEN** - Fill screen with character and/or colors.
 - **[FILL TILEMAP](BASIC-FILL-TILEMAP-Statement)** - Fill tilemap with specified tile, attributes and palette.
 - **[FOR ... TO ... STEP](BASIC-Flow-Control-Commands#for--to--step-) and [NEXT](BASIC-Flow-Control-Commands#next)** - Initiate, iterate, and end a _FOR_ loop.
 - **[FRE()](BASIC-FRE-Function)** - Return amount of unused variable and array or string space (after forcing garage collection).
 - **[GET ARGS](BASIC-ARGS-Statements-and-Functions)** - Get passed arguments.
 - **[GET SCREEN](BASIC-GET-SCREEN-Statement) and [GET TILEMAP](BASIC-GET-TILEMAP-Statement)** - Copy text screen or tilemap clip to array or string variable.
 - :warning: **GETKEY and GETKEY$** - Wait for key and return as ASCII code or string.
 - **[GETPALETTE$](BASIC-GETPALETTE$-Function)** - Return palette content.
 - **[GETSPRITE$](BASIC-GETSPRITE$-Function)** - Return sprite attributes. 
 - **[GETTILE$](BASIC-GETTILE$-Function)** - Return tile data.
 - **[GOSUB](BASIC-Flow-Control-Commands#gosub)** - Branch to subroutine or label.
 - **[GOTO](BASIC-Flow-Control-Commands#goto)** - Branch to line or label.
 - **[HEX$()](BASIC-HEX-Function)** and **DEC()** - Convert byte, integer or ASCII string into hexadecimal string or hexadecimal string into integer,
 - **[IF ... THEN](BASIC-Flow-Control-Commands#if--then-)** - Branch to line or execute statements if expression evaluates to true.
 - **[IN()](BASIC-IN-Function)** and **[OUT](BASIC-OUT-Statement)** - Read or write one or more bytes from or to one or more Z80 ports.
 - :warning: **INDEX(), INMEM(), and INSTR()** - Search for string in array, memory, or string.
 - :warning: **INKEY and INKEY$** - Return most recently pressed key as integer or string.
 - [**INPUT**](BASIC-INPUT-Statement) - Prompt for keyboard input and assigns entries to variables.
 - **[INT()](BASIC-INT-Function)** - Return expression rounded down to nearest integer.
 - **[JOY()](BASIC-JOY-Function)** - Read one or both game controllers.
 - **[KEY()](BASIC-KEY-Function)** - Check if key is currently pressed.
 - **[LEFT$()](BASIC-LEFT$-Function)** - Return or replace substring.
 - **[LEN()](BASIC-LEN-Function)** - Return length of string.
 - **[LET](BASIC-LET-Statement)** - Define and assigns value to variable.
 - **[LIST](BASIC-LIST-Command#list)** and **[LLIST](BASIC-LIST-Command#llist)** - Print program lines to screen or printer.
 - **[LOAD](BASIC-LOAD-Statement)** - Load BASIC program, binary file, or array data into memory.
 - :warning: **LOAD DIR** - Load disk directory into string array.
 - **[LOAD FNKEYS](BASIC-LOAD-FNKEYS-Statement)** - Load function key definitions from file.
 - **[LOAD PALETTE](BASIC-LOAD-PALETTE-Statement)** - Load file data ino palette.
 - :warning: **LOAD PT3** - Load PT3 track into PT player buffer.
 - :warning: **LOAD SCREEN** - Load file data screen.
 - **[LOCATE](BASIC-LOCATE-Statement)** - Move text cursor to specified position.
 - **[LOG()](BASIC-Math-Functions#log)** - Return natural logarithm of argument.
 - :warning: **LOOP PT3** - Play specified or previously loaded PT3 track repeatedly.
 - :warning: **LPOS** - Return current column position of printer.
 - **[LPRINT](BASIC-PRINT-Statement#lprint)** - print text to the attached serial printer.
 - **[MID$()](BASIC-MID$-Function)** - Return or replace substring.
 - :warning: **MKDIR** - Create directory.
 - :warning: **MOUSEB, MOUSEW, MOUSEX, and MOUSEY** - Return mouse button status, wheel delta, and position.
 - **[NEW](BASIC-NEW-Command)** - Delete program and clears all variables.
 - **[ON GOSUB, ON GOTO, and ON ERROR](BASIC-ON-Statement)** - Branch to line or subroutine specified by expression or error condition.
 - **[PAD$()](BASIC-PAD-Function)** - Return padded string.
 - **[PAUSE](BASIC-PAUSE-Statement)** - Halt program execution until key is pressed.
 - **PAUSE PT3** - Pause currently playing PT3 track.
 - **[PEEK(), PEEK$(), DEEK()](BASIC-PEEK-and-DEEK-Functions)** - Read byte, string, or integer from memory.
 - **PEEKCOLOR(), PEEKCOLOR$(), PEEKSCREEN(), and PEEKSCREEN$()** - Read byte or string from screen or color RAM.
 - **[PLAY PT3](BASIC-PLAY-PT3-Statement) and [PLAY SAMPLE](BASIC-PLAY-SAMPLE-Statement)** - Play PT3 or digitized sound.
 - **[POKE and DOKE](BASIC-POKE-and-DOKE-Statements)** - Write byte, integer, or string to memory.
 - **[POKE COLOR and POKE SCREEN](BASIC-POKE-SCREEN-and-POKE-COLOR-Statements)** - Write byte or string to screen or color RAM.
 - **POS(_expression_)** - Return current cursor column.
 - **POSX and POSY** - Return last draw position.
 - **[PSET, PRESET, and POINT](BASIC-PSET-and-PRESET-Statements-and-POINT-Function)** - Draw, erase, or return status of bloxel or pixel.
 - **PRINT, LPRINT, TAB(), and SPC().** - Print text to screen or printer.
 - **PSG** - Write bytes to PSG register
 - **PT3LOOP and PT3STATUS** - Return PT3 player loop flag and play/pause status.
 - **[PUT SCREEN](BASIC-PUT-SCREEN-Statement)** - Copy clip from array or string variable to text screen.
 - **[PUT TILEMAP](BASIC-PUT-TILEMAP-Statement)** - Copy clip from array or string variable to tilemap.
 - **READ** - Read values from data statements into variables.
 - **REM** - Denotes comment.
 - **RENAME** - Rename file or directory
 - **RESUME** - Clear error condition and continues program execution at specified line
 - **RESUME PT3** - Resume playing paused PT3 track.
 - **RESET** - Set all array elements to 0 or empty string and collect garbage if string array.
 - **RESET PALETTE** - Reset palette to default RGB values.
 - **RESET SCREEN** - Reset current text screen to default settings.
 - **RESTORE** - Reset READ/DATA pointer to beginning of program or specified line.
 - **RETURN** - Resume program execution after GOSUB, optionally returning results.
 - **[RGB$()](BASIC-RGB-Function)** - Return string representing a single palette entry.
 - **[RIGHT$()](BASIC-RIGHT$-Function)** - Return or replace substring.
 - **RND()** - Return new or previous psuedo-random number or seeds the random number generator.
 - **RUN** - Execute current basic program or load and execute program, cartridge image, or FPGA core.
 - **[SAVE](BASIC-SAVE-Statement)** - Write BASIC program, memory, or array data to file.
 - **SAVE FNKEYS _filespec_** - Save function key definitions to file.
 - **[SAVE PALETTE](BASIC-SAVE-PALETTE-Statement)** - Save palette contents to file.
 - **[SCREEN](BASIC-SCREEN-Statement)** - Set screen mode.
 - **SET CHRDEF and GETCHRDEF()** - Redifine character or get character definition.
 - **[SET COLOR](BASIC-SET-COLOR-Statement)** - Enable or disable color printing mode
 - **[SET FAST](BASIC-SET-FAST-Statement)** - Enable or disables turbo mode.
 - **[SET FNKEY](BASIC-SET-FNKEY-Statement)** - Set auto-typed text when function key is pressed.
 - **SET KEY** - Set alternate keyboard port mode.
 - **[SET PALETTE](BASIC-SET-PALETTE-Statement)** - Set palette entries.
 - **[SET SAVE ASC ON|OFF](BASIC-SET-SAVE-Statement)** - Enable or disable forced saving of BASIC programs in ASCII format.
 - **[SET SPRITE](BASIC-SETSPRITE-Statement)** - Set sprite properties.
 - **[SET TILE](BASIC-SET-TILE-Statement)** - Write tile definition video RAM.
 - **[SET TILEMAP and SET TILEMAP OFFSET](BASIC-SET-TILEMAP-Statement)** - Set tilemap cell attributes or scroll tilemap.
 - **SGN()** - Return signum of expression.
 - **SIN()** - Return sine of argument.
 - **SOUND ()** - Generate a tone through the television speaker.
 - **SPLIT and JOIN** - Split delimited string into string array elements and vice-versa.
 - **SQR()** - Return square root of argument.
 - **STASH SCREEN, RESTORE SCREEN, and SWAP SCREEN** - Copy current text screen to or from or swap with respective screen buffer.
 - **STOP** - Interrupt program execution.
 - **STOP PT3** - Stop currently playing PT3 track.
 - **STR$()** - Convert floating point number to ASCII string.
 - **[STRING$()](BASIC-STRING-Function)** - Create string of repeated character.
 - **STRPTR()** - Return address of text for string variable.
 - **SWAP BITMAP|TILEMAP** - _Not implemented_
 - **SWAP VARS** - Swap contents of two variables.
 - **TAN()** - Return tangent of argument.
 - **TILEMAP, TILEMAPX and TILEMAPY** - Return tilemap cell propreties or X-offset and Y-offset of tilemap.
 - **[TIME$](BASIC-DATE-and-TIME-Functions)** - Return the current time.
 - **[TIMER](BASIC-TIMER-Function)** - Set and start jiffy timer or eeturn timer count.
 - **TRIM$(), TRIML$(), and TRIMR$()** - Remove characters from left, right, or both ends of string.
 - **TRIMDIR$() and TRIMEXT$()** - Remove path or extension from filespec.
 - **TRON and TROFF** - Enable or disable line number tracing.
 - **[USE CHRESET, GETCHRSET, LOAD CHRSET, and SAVE CHRSET](BASIC-CHRSET-and-CHRDEF-Statements)** - Load character, acivate and query current character set.
 - **USR()** - Call user-defined machine language routine passing argument and returning result.
 - **VAL()** - Convert ASCII string to floating point number.
 - **VARPTR()** - Return address of variable, array element, or array
 - **VER() and VER$()** - Return System or plusBASIC version as integer or printable string.

--

 - :x: **CIRCLE** - _Not implemented_
 - :x: **CLOSE** - _Not implemented_
 - :x: **DEF USR** - _Not implemented_
 - :x: **EDIT** - _Not implemented_
 - :x: **LINE** - _Not implemented_
 - :x: **LINEH** - _Not implemented_
 - :x: **LINEV** - _Not implemented_
 - :x: **LOAD BITMAP** - _Not implemented_
 - :x: **LOAD TILEMAP** - _Not implemented_
 - :x: **MENU** - _Not implemented_
 - :x: **OPEN** - _Not implemented_
 - :x: **RESTORE BITMAP|TILEMAP|PALETTE _palette_{,...}** - _Not implemented_
 - :x: **SAVE BITMAP** - _Not implemented_

 - :x: **SAVE SCREEN** - _Not implemented_
 - :x: **SAVE TILEMAP** - _Not implemented_
 - :x: **STASH BITMAP|TILEMAP|PALETTE _palette_{,...}** - _Not implemented_
 - :x: **WRITE** - _Not implemented_