








## ON ... GOTO

***
## ON ... GOSUB


Format: ON <expression> GOTO <list of line nuinbers>
ON <expression> GOSUB <list of line number s>
Versions: 8K, Extended, Disk
Purpose: To branch to one of several specified line
numbers , depending on the value returned when an
expression is evaluated.
Remarks: The value of <expression> determines which line
number in the list will be used for branching.
For example, if the value ife three, the third
line number in the list will be the destination
of the branch. (If the value is a non-integer,
the fractional portion is rounded.)
In the ON.. ,00506 statement, each line number in
the list must be the first line number of a
subroutine.
If the value of <expression> is zero or greater
than the number of items in the list (but less
than or equal to 255) , BASIC continues with the
next executable statement. If the value of
<expression> is negative or greater than 255, an
"Illegal function call" error occurs.
Example: 100 ON L-1 GOTO 150,300,320,390


Enable or Disable error trapping.
### FORMAT:
  - ON ERROR GOTO *line number*
    - Action: Enables error trapping and specifies the first line of the error handling subroutine.
      - Once error trapping has been enabled all errors detected, including direct mode errors , will cause a jump to the specified error handling subroutine
      - If **line number* does not exist, an UL error results.
      - If an error occurs during execution of an error handling subroutine, the BASIC error message is printed and execution terminates.
        - Error trapping does not occur within the error handling subroutine.
  - ON ERROR GOTO 0
    - Action: Disables error trapping.
      - Subsequent errors will print an error message and halt execution.
      - An ON ERROR GOTO statement that appears in an error trapping subroutine causes MX BASIC to stop and print the error message for the error that caused the trap.
        - To prevent this, use CLEAR ERR or RESUME *line number* before the ON ERROR GOTO 0.
      - It is recommended that all error trapping subroutines execute an ON ERROR GOTO 0 if an error is encountered for which there is no recovery action.
### EXAMPLE:
```
10 ON ERROR GOTO 100
20 NEXT
30 PRINT "I get skipped"
100 PRINT ERR(-1)
110 PRINT ERR(0)
120 PRINT ERR(1)
```
> Sets line 100 as the error handler, forces an error (NEXT without FOR) in line 20, then jumps to 100 and prints `100` for the error handler line, then the error number, then the line the error occurred on `20`.
