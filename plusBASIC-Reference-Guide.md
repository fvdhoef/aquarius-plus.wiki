***This PAGE is in ACTIVE development. Thank you for your patience as we balance coding with documentation.***
## Overview ##
In many 8-bit systems like the **Aquarius<sup>+</sup>**, the default language for interacting with and programming is **BASIC**. Developed in 1963 by John Kemeney and Thomas Kurtz as a "**B**eginner's **A**ll-purpose **S**ymbolic **I**nstruction **C**ode", BASIC was originally designed as an interactive mainframe timesharing language. It's commands are English-like, and the simplicity of the loops and branching elements are easy for new programmers to grasp.

The **Aquarius<sup>+</sup>** uses a modern implementation of the original Aquarius BASIC called **plusBASIC** with features from a variety of sources, including Extended BASIC, USB BASIC, MX BASIC, and GW-BASIC. The goal is to allow programs written for the original Aquarius to run, as-is, so that the legacy software will continue to function. Software that has been released for the Micro Expander / Aquarius MX should also run, as most of the commands are structured in the same way. It was developed by Curtis F. Kaylor beginning in July 2023 in response to the need to update the original USB BASIC 1.1 port (from the Aquarius Micro Expander / MX) to something that can intelligently use the new hardware features. Curtis' development of MX BASIC 2.0 made him the ideal candidate to expand the language for the **Aquarius<sup>+</sup>**. **plusBASIC** is a collection of commands from various sources, including Aquarius/MS BASIC, Extended BASIC, USB and MX BASIC, and others.

## Immediate vs. Program Modes ##
When interacting with a command-line based system like the **Aquarius<sup>+</sup>**, there are tasks that need to be done quickly, without writing a program to execute them. This is known as **Immediate Mode**, where commands are entered in a single line with no line numbers preceeding them. To begin we'll perform two tasks. The first is the `FRE(0)` command, which returns the amount of **FREe** RAM available for a BASIC program. It is just a number, so to show it on the screen, we have to tell the system to show it by using the `PRINT` command in front of it. Next is the command to list the contents of the current **DIRrectory** on the SD card, `DIR`. It already prints out the contents to the screen, so we don't have to add the `PRINT` command in front of it (in fact, the **Aquarius<sup>+</sup>** will complain if we do!). So, here are our two **immediate mode** commands:

**Immediate Mode Example**
```
PRINT FRE(0)
-32280
Ok
DIR
23-08-09 14:44 <DIR> demos
23-08-09 14:44 <DIR> games
23-08-09 14:44 <DIR> music
23-08-09 14:44 <DIR> roms
Ok
``` 
We could even string the two **immediate mode** commands together by using the `:` joining command...

**Immediate Mode Compound Statement Example**
```
PRINT FRE(0):DIR
-32274
23-08-09 14:44 <DIR> demos
23-08-09 14:44 <DIR> games
23-08-09 14:44 <DIR> music
23-08-09 14:44 <DIR> roms
Ok
``` 
This allows a small amount of sequential processing to be done in a single **immediate mode** command. Using **immediate mode** commands will become second nature to you, the more you interact with the **Aquarius<sup>+</sup>**. We'll cover more of **immediate mode** commands later, but for now you have a simple, direct way of interacting with the system.

Sometimes more logic or user interaction is needed, so a series of commands need to be chained together to complete the task along with looping, branching, or user input. This is known as **Program Mode**. In **program mode** commands are entered as a series of lines, each preceeded by a sequence of line numbers:

**Program Mode Example**
```
10 print fre(0)
20 dir
run
-32291
23-08-09 14:44 <DIR> demos
23-08-09 14:44 <DIR> games
23-08-09 14:44 <DIR> music
23-08-09 14:44 <DIR> roms
Ok
```
The above program does the same thing as the compound **immediate mode** commands, but it does so in one program that is easy to execute. Note that we use the **immediate mode** command `RUN` to make the program work. If we wanted to see the list of program commands, we would use the **immediate mode** command `LIST`. If we wanted to change any of the lines, we could retype or edit them, but that is a topic for later.

We could save this program for later use by entering the **immediate mode** command `SAVE "FRE-DIR.BAS"`, which would save this program to the current directory as a BASIC program file named "FRE-DIR.BAS". We could then use the **immediate mode** command `LOAD "FRE-DIR.BAS"` to put the program into memory, and then use the **immediate mode** command `RUN` to execute it, or we could combine the two commands into `RUN "FRE-DIR.BAS"` to load and run the program in one step.

## Miscellaneous Documentation

 - **[plusBASIC Quick Reference](plusBASIC-Quick-Reference)**

## plusBASIC Programming Concepts ##

- **[Numeric and String Literals](BASIC-Numeric-and-String-Literals)**
- **[Variable and Arrays](BASIC-Variable-and-Arrays)**
- **[Line Numbers and Labels](Line-Numbers-and-Labels)**

## plusBASIC Operators ##
 - **[Arithmetic Operators](BASIC-Expressions-and-Operators#arithmetic-operators)** - '+' '-' '*' '/' 'MOD' '^' 
 - **[Relational Operators](BASIC-Expressions-and-Operators#relational-operators)** - '=' '<>' '<' '>' '<=' '>=' 
 - **[Logical Operators](BASIC-Expressions-and-Operators#logical-operators)** - 'NOT' 'OR' 'AND' 'XOR'
 - **[String Operators](BASIC-Expressions-and-Operators#string-operations)** - '+' '%'  

## plusBASIC Statements and Functions ##

 - **ABS()** - Return absolute value of expression.
 - **ARGS and ARGS()** - Return RUN argument(s).
 - **[ASC() and ASC$()](BASIC-ASC-Function)** - Convert string to ASCII code or hexadecimal string.
 - **ATN()** - Return arctangent of argument.
 - **[CALL](BASIC-CALL-Statement)** - Executes machine language routine at address, optionally passing arguments into the associated registers.
 - **CD and CD$** - Set or display, and return current directory.
 - **CHR$()** - Convert ASCII value to string.
 - :zzz:**CIRCLE** - Not implemented
 - **CLEAR** - Clear all variables, optionally allocating string text space and top of BASIC RAM.
 - **CLEAR BITMAP** - Clear bloxel or bitmap screens.
 - **CLOAD and CSAVE** - Load, verify or save program or load array data from or to cassette.
 - :zzz: **CLOSE** - _Not implemented_
 - **[CLS](BASIC-CLS-Statement)** - Clear the text screen.
 - **[COLOR](BASIC-COLOR-Statement-and-Function)** - Set or return default bitmap colors.
 - **[COMPARE ()](BASIC-COMPARE-Function)** - Compare numeric arrays or blocks of memory.
 - **CONT** - Resume program execution after STOP, Ctrl-C/Escape, or error.
 - **[COPY](BASIC-COPY-Statement)** - Copy text screen to serial printer or bytes from one block of memory to another.
 - **COS()** - Return cosine of argument.
 - **DATA _literal_{,...}** - Define data for `READ` statement.
 - **[DATE$ and DATETIME$](BASIC-DATE-and-TIME-Functions)** - Return the current date or date and time
 - **DEC()** - Convert hexadecimal string to integer.
 - **[DEEK()](BASIC-PEEK-and-DEEK-Functions)** - Read integer from memory.
 - **[DEF ATTRLIST](BASIC-DEF-ATTRLIST-Statement)** - Create a string list of sprite and/or tile attributes.
 - **DEF FN** - Define user-defined function.
 - **DEF INTLIST** - Create a string list of integers.
 - **[DEF PALETTELIST](BASIC-DEF-PALETTELIST-Statement)** - Create a string list of palette numbers.
 - **[DEF RGBLIST](BASIC-DEF-RGBLIST-Statement)** - Create a string list of RGB values.
 - **[DEF SPRITE](BASIC-DEF-SPRITE-Statement)** - Create a sprite definition.
 - **[DEF TILELIST](BASIC-DEF-TILELIST-Statement)** - Create a string list of palatte indexes.
 - :zzz: **DEF USR=_address_** - _Not implemented_
 - **DIM** - Create and allocates one or more arrays.
 - **DIR** - Display disk directory.
 - **[DOKE](BASIC-POKE-and-DOKE-Statements)** - Write integer to memory.
 - :zzz: **EDIT** - _Not implemented_
 - **END** - Terminate program execution.
 - **ERASE** - Remove array from memory.
 - **EVAL()** - Evaluate expression in string.
 - **EXP()** - Return argument to the power of mathematical constant _e_.
 - **FILEDIR$() and FILEEXT$()** - Extract path or extension from filespec.
 - **FILL** - Fill block of memory.
 - **FILL BITMAP** - Fill bitmap screen with specified color(s).
 - **FILL SCREEN** - Fill screen with character and/or colors.
 - **[FILL TILEMAP](BASIC-FILL-TILEMAP-Statement)** - Fill tilemap with specified tile, attributes and palette.
 - **FOR ... TO ... STEP and NEXT** - Initiate and end a _FOR_ loop.
 - **FRE()** - Return amount of unused variable and array or string space (after forcing garage collection).
 - **GET ARGS** - Read arguments from argument list after `GOSUB`.
 - **[GET SCREEN](BASIC-GET-SCREEN-Statement) and [GET TILEMAP](BASIC-GET-TILEMAP-Statement)** - Copy text screen or tilemap clip to array or string variable.
 - **GETCHRSET** - Return character set currently in use.
 - **GETKEY and GETKEY$** - Wait for key and return as ASCII code or string.
 - **[GETPALETTE$](BASIC-GET-TILEMAP-Statement), [GETSPRITE$](BASIC-GETSPRITE-Function), and [GETTILE$](BASIC-GETTILE-Function)** - Return palette contents, sprite attributes, or return tile data.
 - **GOSUB and GOTO** - Branch to subroutine or line.
 - **[HEX$](BASIC-HEX-Function)** - Convert byte, integer or ASCII string into hexadecimal string.
 - **IF ... THEN** - Branch to line or execute statements if expression evaluates to true.
 - **[IN()](BASIC-IN-Function)** - Read a Z80 I/O port.
 - **INDEX(), INMEM(), and INSTR()** - Search for string in array, memory, or string.
 - **INT()** - Return expression rounded down to nearest integer.
 - **INKEY and INKEY$** - Return most recently pressed key as integer or string.
 - **INPUT {_stringliteral_;}_var_{,...}** - Prompt for keyboard input and assigns entries to variables.
 - **JOY()** - Read one or both game controllers.
 - **[KEY()](BASIC-KEY-Function)** - Check if key is currently pressed.
 - **LEFT$()** - Return the first up to _len_ characters of string.
 - **LEN()** - Return length of string.
 - **LET** - Define and assigns value to variable.
 - :zzz: **LINE, LINEH, and LINEV** - Not implemented
 - **LIST and LLIST {_lineref_}]** - Print program lines to screen or printer.
 - **[LOAD](BASIC-LOAD-Statement)** - Load BASIC program, binary file, or array data into memory.
 - :zzz: **LOAD BITMAP** - _Not implemented_
 - **[LOAD CHRSET _filespec_](BASIC-CHRSET-Statements#load-chrset)** - Load character set into alternate character buffer.
 - **LOAD DIR _filespec_,\*_array_** - Load disk directory into string array.
 - **[LOAD FNKEYS _filespec_](BASIC-LOAD-FNKEYS-Statement)** - Load function key definitions from file.
 - **[LOAD PALETTE _p_,_filespec_](BASIC-LOAD-PALETTE-Statement)** - Load file data ino palette.
 - **LOAD PT3 _filespec_** - Load PT3 track into PT player buffer.
 - **LOAD SCREEN _filespec_** - Load file data screen.
 - :zzz: **LOAD STRING** - _Not implemented_
 - :zzz: **LOAD TILEMAP** - _Not implemented_
 - **LOCATE(BASIC-LOCATE-Statement)** - Move text cursor to specified position.
 - **LOG(_float_)** - Return natural logarithm of argument.
 - **LOOP PT3 {_filespec_}** - Play specified or previously loaded PT3 track repeatedly.
 - **LPOS(_expression_)** - Return current column position of printer.
 - **LPRINT TAB(_integer_)|SPC(_integer_)|_expression_|;|,{...}** - Output data to printer.
 - :zzz:**MENU** - Not implemented
 - **MID$()** - Return or replace substring.
 - **MKDIR _dirname_** - Create directory.
 - **MOUSEB, MOUSEW, MOUSEX, and MOUSEY** - Return mouse button status, wheel delta, and position.
 - **NEW** - Delete program and clears all variables.
 - **[ON GOSUB, ON GOTO, and ON ERROR](BASIC-ON-Statement)** - Branch to line or subroutine specified by expression or error condition.
 - :zzz: **OPEN** - _Not implemented_
 - **[OUT](BASIC-OUT-Statement)** - Write to a Z80 port.
 - **[PAD$()](BASIC-PAD-Function)** - Return padded string.
 - **[PAUSE](BASIC-PAUSE-Statement)** - Halt program execution until key is pressed.
 - **PAUSE PT3** - Pause currently playing PT3 track.
 - **[PEEK and PEEK$](BASIC-PEEK-and-DEEK-Functions)** - Read byte or string from memory.
 - **PEEKCOLOR, PEEKCOLOR$, PEEKSCREEN, and PEEKSCREEN$** - Read byte or string from screen or color RAM.
 - **[PLAY PT3](BASIC-PLAY-PT3-Statement) and [PLAY SAMPLE](BASIC-PLAY-SAMPLE-Statement)** - Play PT3 or digitized sound.
 - **[POKE](BASIC-POKE-and-DOKE-Statements)** - Write byte or string to memory.
 - **[POKE COLOR and POKE SCREEN _address_,_byte_](BASIC-POKE-SCREEN-and-POKE-COLOR-Statements)** - Write byte or string to screen or color RAM.
 - **POS(_expression_)** - Return current cursor column.
 - **POSX and POSY** - Return last draw position.
 - **[PSET, PRESET, and POINT](BASIC-PSET-and-PRESET-Statements-and-POINT-Function)** - Draw, erase, or return status of bloxel or pixel.
 - **PRINT TAB(_integer_)|SPC(_integer_)|_expression_|;|,{...}** - Display data on screen.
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
 - :zzz: **RESTORE BITMAP|TILEMAP|PALETTE _palette_{,...}** - _Not implemented_
 - **RESTORE SCREEN** - Copy respective screen buffer to current text screen..
 - **RETURN** - Resume program execution after GOSUB, optionally returning results.
 - :zzz: **[RGB(_r_,_g_,_b_)](BASIC-RGB-Function)** - _Not implemented_
 - **[RGB$()](BASIC-RGB-Function)** - Return string representing a single palette entry
 - **RIGHT$()** - Return the last up to _byte_ characters of string.
 - **RND()** - Return new or previous psuedo-random number or seeds the random number generator.
 - **RUN** - Execute current basic program or load and execute program, cartridge image, or FPGA core.
 - **[SAVE](BASIC-SAVE-Statement)** - Write BASIC program, memory, or array data to file.
 - :zzz: **SAVE BITMAP** - _Not implemented_
 - **SAVE FNKEYS _filespec_** - Save function key definitions to file.
 - **[SAVE PALETTE _p_,_filespec_](BASIC-SAVE-PALETTE-Statement)** - Save palette contents to file.
 - :zzz: **SAVE SCREEN** - _Not implemented_
 - :zzz: **SAVE TILEMAP** - _Not implemented_
 - **[SCREEN {_text_},{_graphics_},{_sprites_},{_priority_},{_remap_}](BASIC-SCREEN-Statement)** - Set screen mode.
 - **[SET COLOR](BASIC-SET-COLOR-Statement)** - Enable or disable color printing mode
 - **[SET FAST ON|OFF](BASIC-SET-FAST-Statement)** - Enable or disables turbo mode.
 - **[SET FNKEY _key_ TO _string_](BASIC-SET-FNKEY-Statement)** - Set auto-typed text when function key is pressed.
 - **SET KEY _mode_** - Set alternate keyboard port mode.
 - **[SET PALETTE _palette_{,_index_} TO _rgblist_](BASIC-SET-PALETTE-Statement)** - Set palette entries.
 - **[SET SAVE ASC ON|OFF](BASIC-SET-SAVE-Statement)** - Enable or disable forced saving of BASIC programs in ASCII format.
 - **[SET SPRITE](BASIC-SETSPRITE-Statement)** - Set sprite properties.
 - **[SET TILE](BASIC-SET-TILE-Statement)** - Write tile definition video RAM.
 - **[SET TILEMAP and SET TILEMAP OFFSET](BASIC-SET-TILEMAP-Statement)** - Set tilemap cell attributes or scroll tilemap.
 - **SGN()** - Return signum of expression.
 - **SIN()** - Return sine of argument.
 - **SOUND ()** - Generate a tone through the television speaker.
 - **SPLIT** - Split delimited string into string array elements.
 - **SQR()** - Return square root of argument.
 - :zzz: **STASH BITMAP|TILEMAP|PALETTE _palette_{,...}** - _Not implemented_
 - **STASH SCREEN** - Copy current text screen to respective screen buffer.
 - **STOP** - Interrupt program execution.
 - **STOP PT3** - Stop currently playing PT3 track.
 - **STR$(_float_)** - Convert floating point number to ASCII string.
 - **[STRING$()](BASIC-STRING-Function)** - Create string of repeated character.
 - **STRPTR()** - Return address of text for string variable.
 - **SWAP BITMAP|TILEMAP** - _Not implemented_
 - **SWAP SCREEN** - Stop current text screen with respective screen buffer.
 - :zzz: **SWAP VARS _var_,_var_** - _Not implemented_
 - **TAN()** - Return tangent of argument.
 - **TILEMAP, TILEMAPX and TILEMAPY** - Return tilemap cell propretiresor X-offset and Y-offset of tilemap.
 - **[TIME$](BASIC-DATE-and-TIME-Functions)** - Return the current time.
 - **[TIMER](BASIC-TIMER-Function)** - Set and start jiffy timer or eeturn timer count.
 - **TRIM$(), TRIML$(), and TRIMR$()** - Remove characters from left, right, or both ends of string.
 - **TRIMDIR$() and TRIMEXT$()** - Remove path or extension from filespec.
 - **TRON and TROFF** - Enable or disable line number tracing.
 - **[USE CHRSET](BASIC-CHRSET-Statements#use-chrset)** - Copy specified character set to character RAM.
 - **USR()** - Call user-defined machine language routine passing argument and returning result.
 - **VAL()** - Convert ASCII string to floating point number.
 - **VARPTR()** - Return address of variable, array element, or array
 - **VER() and VER$()** - Return System or plusBASIC version as integer or printable string.
 - :zzz: **WRITE** - _Not implemented_
