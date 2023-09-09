# OUT

**TYPE:** _USB BASIC_ System statement

***
**FORMAT:**  OUT _port_ , _byte_

**Action:** Sends _byte_ to the I/O port _port_.
 - _port_ is an expression that reduces to in integer in the range 0 to 255.

***Examples of OUT:***

` OUT 246, 12 `
> Send a value of 12 to the SOUND chip

` 10 X=14:OUT 254, X `
> Send a value of 14 to the Cassette sound port

***
**FORMAT:**  OUT _address_ , _byte_

**Action:** Writes _byte_ to the I/O port specified by the least significant byte of _address_.
  - _address_ is an expression that reduces to in integer in the range -32768 to 32767.
  - *Advanced:* During the write, _address_ is put on the Z80 address bus.

***
plusBASIC enhancement

  - _address_ can be a in the range -65535 and 65535 ($0000 to $FFFF).
