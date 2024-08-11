# FRE

**TYPE:** [_BASIC_ Function](BASIC-Statement-and-Function-Types)

**FORMAT:** FRE ( _number_ )

**Action:** Returns the amount of RAM available to a BASIC program and its variables. 
  - In Aquarius BASIC and plusBASIC prior to v0.22y, the value of _number_ does not affect the result (see below for more).
  - Returns an integer in the range of -32768 through 32767 (see below for more options).
  - If a program tries to use more space than is available, [Out of memory](plusBASIC-Error-Messages) results.

***Examples:***

` PRINT FRE(0) `

` 10 X = (FRE(K)-1000)/7 `

` 950 IF FRE(0)< 100 THEN PRINT "NOT ENOUGH ROOM" `

**FORMAT:** FRE ( _string_ )

**Action:** Returns the amount of space available for string variables. 
  - Forces a garbage collection (removing all unused strings) before calculating the available space.
  - The expression in parentheses can have any valid string, and it is not used in the calculation.
  - If a program tries to use more string space than is available, [Out of string space](plusBASIC-Error-Messages) results.

***Examples:***

` PRINT FRE("") `

` 10 IF FRE("")<255 THEN PRINT "Not enough string space":END `

***
_plusBASIC v0.22y enhancement_

**FORMAT:** FRE ( _number_ )
 - If _number_ < 0, works as above, but always returns a positive number.
   - This is preferred over using FRE(0).
 - If _number_ = 0, works as above.
 - If _number_ = 1, returns the total size of string space (as set by the first argument of CLEAR).
 - If _number_ = 2, returns the top of BASIC memory (as set by the second argument of CLEAR).
 - Any other numeric argument results in [Illegal quantity](plusBASIC-Error-Messages).
