# LOCATE

**TYPE:** [_Extended BASIC_ I/O statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** LOCATE _column_ , _row_

**Action:** Moves the cursor to the specified spot on the screen.
  - *column* is an expression which can be reduced to an integer in the range 1 to 18.
    - The leftmost and rightmost columns (0 and 39) cannot be used.
  - *row* is an expression which can be reduced to an integer in the range 1 to 23.
    - The top and bottom rows (0 and 25) cannot be used.

***Examples of LOCATE:***

` LOCATE 1,1:print"Hello" `
> Prints `Hello` at top left of screen.

` CLS:LOCATE 19,11:PRINT"&" `
> Clears the screen and prints `&` in the middle of the screen.
