# CALL

**TYPE:** [_USB BASIC_ System statement](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-Statement-and-Function-Types)

***

**FORMAT:** CALL _address_

**Action:** Causes Z80 to jump from it's current instruction location to _address_. 
 - *address* must be a 16 bit signed integer in the range -32768 and 32767.
 - There must be valid machine language at _address, or the Aquarius<sup>+</sup> will crash.

***Examples of CALL type:***

` CALL 15616 `
> Begin executing machine code stored at memory location 15616.

***
_S3 BASIC enhancement_

 - *address* can be a 16 bit integer in the range -65535 and 65535 ($0000 to $FFFF).

