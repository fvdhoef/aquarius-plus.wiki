# CALL

**TYPE:** _USB BASIC_ System statement

**FORMAT:** CALL _address_

**Action:** Causes Z80 to jump from it's current instruction location to _address_. 
 - *address* must be a 16 bit signed integer in the range -32768 and 32767.
 - There must be valid machine language at _address_, or the Aquarius<sup>+</sup> will crash.

<details><summary>Examples:</summary>

` CALL 15616 `
> Begin executing machine code stored at memory location 15616.

</details>

_S3 BASIC enhancement_

 - *address* can be a 16 bit integer in the range -65535 and 65535 ($0000 to $FFFF).

**_plusBASIC v0.??_ enhancement**

_Coming soon._