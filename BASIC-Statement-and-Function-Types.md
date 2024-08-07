# Functions and Statements

A _BASIC_ function is a _BASIC_ routine that takes one or more arguments and evaluates to a single return value.  

```basic
function(ar1,ar2$)
```

A _BASIC_ statement is a _BASIC_ command with or without space-delineated arguments and without parentheses.

```basic
statement AR1 "some arg"
```

A major difference between functions and statements is that a statement is executed and either succeeds or results in an error, while a function is an expression that returns a value, or can be evaluated to a value.



## BASIC Statement and Function Type Origins and Progression

- _BASIC_ statements and functions are from the original Aquarius BASIC ROMS present on the original hardware.   Original BASIC (S1 & S2) = 8K motherboard ROM. 

- _Extended_ _BASIC_ statements and functions were added by the Extended BASIC add-on cartridge. Extended BASIC = Original BASIC in ROM + 4K cartridge ROM.

- _USB_ _BASIC_ statements and functions were present on various cartridges.   USB BASIC = Original BASIC ROM + 16K cartridge ROM.

- _MX_ _BASIC_ is a branch of the BASIC implementation that has some overlap and some differences.  MX BASIC = Original BASIC ROM + 16K cartridge ROM. 

- _plusBASIC_ statements and functions have been added with the development and implementation of the Aquarius+.  The maximum ROM footprint for plusBASIC is 48K.

A key point is that _MX_ _BASIC_ and earlier run on the original Aquarius hardware, while _plusBASIC_ is specific the Aquarius+ firmware.


## Statement and Function Types
- BASIC arithmetic function
- BASIC conversion function
- BASIC flow control statement
- BASIC system function
- BASIC system statement
- Extended BASIC I/O statement
- USB BASIC disk statement
- USB BASIC string function
- USB BASIC system function
- USB BASIC system statement
- plusBASIC I/O statement
- plusBASIC audio pseudovariable
- plusBASIC conversion function
- plusBASIC disk statement
- plusBASIC flow control statement
- plusBASIC graphics function
- plusBASIC graphics statement
- plusBASIC relational function
- plusBASIC string function
- plusBASIC system function
- plusBASIC system statement


## Statement and Function Categories

- Audio Functions & Statments

- Conversion Functions & Statements
  - [ARGS](BASIC-ARGS-Statements-and-Functions)
  - [ASC](BASIC‐Conversion‐Functions#asc)
  - [DEC](BASIC-Conversion-Functions#dec)
  - DEF BYTELIST
  - DEF INTLIST
  

- Disk Functions & Statements
  - CD
  - CD$

- Flow Control
  - CONT

- Graphic Functions & Statements
  - [COLOR](BASIC-COLOR-Statement-and-Function)
  - ~CIRCLE~
  - CLEAR BITMAP
  - [DEF ATTRLIST](BASIC-DEF-ATTRLIST-Statement)
  - [DEF PALETTELIST](BASIC-DEF-PALETTELIST-Statement)
  - [DEF RGBLIST](BASIC-DEF-RGBLIST-Statement)
  - [DEF SPRITE](BASIC-DEF-SPRITE-Statement)
  - [DEF TILELIST](BASIC-DEF-TILELIST-Statement)
  - [DEF PALLETELIST](BASIC-DEF-PALETTELIST-Statement)
  - [DEF RGBLIST](BASIC-DEF-RGBLIST-Statement)
  - [DEF SPRITE][BASIC-DEF-SPRITE-Statement)
  - [DEF TILELIST](BASIC-DEF-TILELIST-Statement)

- IO Functions & Statements
  - CLOAD
  - ~CLOSE~
  - [CLS](BASIC-CLS-Statement)
  - CSAVE

- Math Functions & Statements
  - [ABS()](BASIC-Math-Functions#abs)
  - [ATN()](BASIC-Math-Functions#atn)

- Relational Functions & Statements
  - [COMPARE](BASIC-COMPARE-Function)

- String Functions & Statements
  - [ASC$()](BASIC‐String#asc)
  - CHR$

- System Functions, Statements, & Pseudo-Variable
  - [ARGS](BASIC-ARGS-Statements-and-Functions#args)
  - [ARGS$](BASIC-ARGS-Statements-and-Functions#args-1)
  - [CALL](BASIC-CALL-Statement#CALL)
  - [CLEAR](BASIC-CLEAR-Statement)
  - [COPY](BASIC-COPY-Statement)
  - [DATE$](BASIC-DATE-and-TIME-Functions#date)
  - [DATETIME$](BASIC-DATE-and-TIME-Functions#datetime)
  - [DEEK](BASIC-PEEK-and-DEEK-Functions#deek)
  - [PEEK](BASIC-PEEK-and-DEEK-Functions#peek)
  - [PEEK$](BASIC-PEEK-and-DEEK-Functions#peek-1)
  - [TIME$](BASIC-DATE-and-TIME-Functions#time)
