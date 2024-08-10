# FRE

**TYPE:** [_BASIC_ Function](BASIC-Statement-and-Function-Types)

**FORMAT:** FRE ( _number_ )

**Action:** Returns the amount of RAM available to a BASIC program and its variables. 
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


---