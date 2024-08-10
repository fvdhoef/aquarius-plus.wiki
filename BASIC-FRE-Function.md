# FRE

**TYPE:** [_BASIC_ Function](BASIC-Statement-and-Function-Types)

**FORMAT:** FRE ( _number_ )

**Action:** Returns the amount of RAM available to a BASIC program and its variables. 
  - The resul
  - The expression in parentheses can have any numeric value, and it is not used in the calculation.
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

**FORMAT:** FRE ( _arg_ )

 - FRE ( 0 )
   - Action: Returns the number of bytes in memory not being used by BASlC.
 - FRE ( 1 )
   - Action: Returns the total size of string space (as set by the first argument of CLEAR).
 - FRE ( 2 ) 
   - Action: Returns the top of BASIC memory (as set by the second argument of CLEAR).
 - FRE ( 3 ) 
   - Action: Returns the top of user memory (the highest value allowed for CLEAR).
 - FRE ( *string* )
   - Action: Forces a garbage collection before returning the number of free bytes of string space. 
     - BASIC will not initiate garbage collection until all free memory has been used up. 
     - Therefore, using FRE("") periodically will result in shorter delays for each garbage collection.
  - Any other argument returns an FC error.
