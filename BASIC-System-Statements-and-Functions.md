# DEF USR

_Coming soon._

***

# DEF USRINT

_Coming soon._

***

# GETSPEED

_Coming soon._

***

# IN

**TYPE:** _USB BASIC_ system function

***

**FORMAT:** IN ( _port_ )

**Action:** Reads a byte from the I/O port specified by _port_.
  - _port_ is an expression that reduces to an integer value in the range 0 to 255.

***Examples of IN:***

` PRINT IN(252) `
> Prints cassette port input status

` S=IN(254) `
> Sets variable S to Printer Ready status

***

**FORMAT:** IN ( _address_ )

**Action:** Reads a byte from the I/O port specified by the least significant byte of *address*.
  - _address_ is an expression that reduces to an integer value in the range -32768 to 32767.
  - Advanced: During the read, _address_ is put on the Z80 address bus.

***

_plusBASIC enhancement_

 - _address_ can be an integer value in the range -65535 and 65535 ($0000 to $FFFF).


# IN$

_Coming soon._

# OUT

**TYPE:** _USB BASIC_ System statement

***
**FORMAT:**  OUT _port_ , _byte_

**Action:** Sends _byte_ to the I/O port _port_.
 - _port_ is an integer expression specifying  the I/O port the byte is to be sent to.
   - If _port_ is in the range 0 through 255, it directly corresponds to the I/O port number.
   - If _port_ is in the ranges -32768 through -1 or 256 through 32767.
     - The the low byte specifies the I/O port to be written to.
     - The high byte is placed on lines 7 through 15 of the address bus.
 - _byte_ is an integer between 0 and 255 specifying the value to be sent to the port.

***Examples of OUT:***

` OUT 246, 12 `
> Send a value of 12 to the SOUND chip

` 10 X=14:OUT 254, X `
> Send a value of 14 to the Cassette sound port

***
plusBASIC _v0.22w_ enhancements

**TYPE:** _plusBASIC_ system statement_

***
**FORMAT:**  OUT _port_ , _bytes_ { ; _port_ , _bytes_ ...}

**Action:** Sends one or more bytes to one or more Z80 I/O ports.
 - _port_ is an integer in the range -65536 through 65535.
   - The low byte of _port_ specifies the I/O port to be written to
   - The high byte of _port_ is place on lines 7 through 15 of the address bus.
 - _bytes_ is is a list of one or more byte values and/or strings, separated by commas.

***Examples of OUT:***

` P$="ABCD":OUT 252,P$ `
> Send bytes with values 64, 65, 66, and 67 to cassette port

` 10 OUT 254,0,$"010203",4 `
> Sends bytes with values 0, 1, 2, 3, and 4, to the printer port.

` OUT $EA,17;$EB,$"0468" `
> Sets the second color of palette 1 to RGB values 6, 4, and 8, respectively.

***
# PAUSE

**TYPE:** _plusBASIC_ system statement_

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

**TYPE:** _plusBASIC v0.24h_ system statement

**FORMAT:** PAUSE UNTIL _condition_

**Action:** As `PAUSE`, but suspends program execution until the specified condition is true.
  - _condition_ is a numeric expression that evaluates to 0 for **false**, or any other number for **true**.

<details><summary>Example</summary>

```
PAUSE UNTIL INKEY OR JOYK(0)
```

> Pause until a keyboard key or game controller button is pressed.

</details>

***
# SET BREAK

_Coming soon._

***
# SET FAST

**TYPE:** _plusBASIC_ system statement_

***

**FORMAT:** SET FAST ON

**Action:** Enables turbo mode (clock speed 7.16MHz)

***

**FORMAT:** SET FAST OFF

**Action:** Disables turbo mode. 

***
# SET SOUND FAST

_Coming soon._

***
# SET SPEED

_Coming soon._


***

# SET USRINT

_Coming soon._


***

# VER

_Coming soon._


***

# VER$

_Coming soon._

***

# WAIT

_Coming soon._
