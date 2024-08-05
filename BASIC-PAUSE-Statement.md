# PAUSE

**TYPE:** [_plusBASIC_ system statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** PAUSE

**Action:** Suspends program execution until a key is pressed.
  - The program continues with the statement following the `PAUSE` after the key is pressed.
  - `Break` will occur if Ctrl-C is pressed.

***

**FORMAT:** KEYWORD _message_

**Action:** As above, but prints the specified message before pausing.
  - _message_ is a string or string expression.

***Example:***

` PAUSE "Press a key `
> Displays the message `Press a key` then waits for a key to be pressed.
