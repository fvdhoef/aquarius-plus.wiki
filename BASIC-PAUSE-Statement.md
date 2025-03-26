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
  - The cursor is **not** moved to the beginning of the next line.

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

<details><summary>Example</summary>

```
PAUSE 60
```

> Pause for 1 second.

</details>

# PAUSE UNTIL

**TYPE:** [_plusBASIC v0.24h_ system statement](BASIC-Statement-and-Function-Types)

**FORMAT:** PAUSE UNTIL _condition_

**Action:** As `PAUSE`, but suspends program execution until the specified condition is true.
  - _condition_ is a numeric expression that evaluates to 0 for **false**, or any other number for **true**.

<details><summary>Example</summary>

```
PAUSE UNTIL INKEY OR JOYK(0)
```

> Pause until a keyboard key or game controller button is pressed.

</details>

