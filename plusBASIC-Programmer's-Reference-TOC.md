# plusBASIC Programmer's Reference Guide - Table of Contents

## Math Functions
 - **[ABS()](BASIC-Math-Functions#abs) and [SGN()](BASIC-Math-Functions#sgn)** - Return absolute value  and signum of argument.
 - **[INT()](BASIC-Math-Functions#INT)** - Return expression rounded down to nearest integer.
 - **[RND()](BASIC-Math-Functions#RND)** - Return new or previous psuedo-random number or seeds the random number generator.
 - **[SIN()](BASIC-Math-Functions#sin), [COS()](BASIC-Math-Functions#cos), [TAN()](BASIC-Math-Functions#tan), [ATN()](BASIC-Math-Functions#ATN)** - Return sine, cosine, tangent, and arctangent of argument.
 - **[SQR()](BASIC-Math-Functions#sqr), [LOG()](BASIC-Math-Functions#log), and [EXP()](BASIC-Math-Functions#exp)** - Return square root of argument, natural logarithm of argument, and argument to the power of _e_.

## String Statements and Functions
 - **[LEFT$()](BASIC-String-Functions#LEFT) and [RIGHT$()](BASIC-String-Functions#RIGHT)** - Return left and right sections of a string.
 - **[MID$()](BASIC-String-Functions#MID)** - Return or replace section of string
 - **[STRING$()](BASIC-STRING-Function)** - Create string of repeated character.
 - **[TRIM$()](BASIC-String-Functions#TRIM), [TRIML$()](BASIC-String-Functions#TRIML), and [TRIML$()](BASIC-String-Functions#TRIML)** - Remove characters from one or both ends of a string.

## Sprite and Tilemap Statements and Functions
 - **[DEF ATTRLIST](BASIC-DEF-ATTRLIST-Statement)** - Create a string list of sprite and/or tile attributes.
 - **[DEF PALETTELIST](BASIC-DEF-PALETTELIST-Statement)** - Create a string list of palette numbers.
 - **[DEF TILELIST](BASIC-DEF-TILELIST-Statement)** - Create a string list of palatte indexes.
 - **[DEF SPRITE](BASIC-DEF-SPRITE-Statement)** - Create a sprite definition.
 - **[SET SPRITE](BASIC-SETSPRITE-Statement) and [GETSPRITE$](BASIC-GETSPRITE$-Function)** - Set and return sprite properties.
 - **[SET TILE](BASIC-SET-TILE-Statement)** - Write tile definition video RAM.
 - **[GETTILE$](BASIC-GETTILE$-Function)** - Return tile data.
 - **[FILL TILEMAP](BASIC-FILL-TILEMAP-Statement)** - Fill tilemap with specified tile, attributes and palette.
 - **[GET TILEMAP](BASIC-GET-TILEMAP-Statement) [PUT TILEMAP](BASIC-PUT-TILEMAP-Statement)** - Copy clip from array or string variable from and to tilemap.
 - **[SET TILEMAP and SET TILEMAP OFFSET](BASIC-SET-TILEMAP-Statement)** - Set tilemap cell attributes or scroll tilemap.
 - :orange_circle: **[TILEMAP(), TILEMAPX TILEMAPY, TILEOFFSET, and TILEOFFSET](BASIC-TILEMAP-Functions)** - Return tilemap cell properties, X-offset or Y-offset of tilemap, or first available tile.
