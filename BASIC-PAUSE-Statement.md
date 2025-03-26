# PAUSE

**TYPE:** [_plusBASIC_ system statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** PAUSE

**Action:** Suspends program execution until a key is pressed.
  - The program continues with the statement following the `PAUSE` after the key is pressed.
  - `Break` will occur if Ctrl-C is pressed unless `SET BREAK OFF` has been executed.

***
**FORMAT:** PAUSE _message_

**Action:** As above, but prints the specified message to the screen before pausing.
  - _message_ is string expression specifying the message to displayed.
  - The cursor is *not* moved to the beginning of the next line.

<details><summary>Example</summary>

```
PAUSE "Press a key"
```

> Displays the message `Press a key` then waits for a key to be pressed.

</details>

***
**FORMAT:** PAUSE _jiffies_

**Action:** As above, but pauses for the specified number of _jiffies_.
  - A _jiffie_ is 1/60th of a second.

***Example:***

` PAUSE 60
> Displays the message `Press a key` then waits for a key to be pressed.
