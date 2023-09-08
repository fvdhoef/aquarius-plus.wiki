# SBUFF Module

This module contains routines to access and manipulate the string buffer. 
 - The string buffer is 256 bytes long and can hold up to 255 characters plus a null terminator.
 - It is used for building strings of arbitrary length.
 - It is stored in the BASIC buffers page, which is temporarily mapped into bank 3 by the routines.

***
## sbuff_create_string
 
 |          |         |
 | -------- | ------- |
 | *Clobbers* | _A_,_B_,_C_,_D_ |
 
*Action:* Creates a BASIC temporary string from the contents of the string buffer.
- Leaves pointer to string descriptor in FAC. 

***Examples:***
` call sbuff_create_string `
> Creates temporary string.

***
## sbuff_get_len

 |            |                        |
 | ---------- | ---------------------- |
 | *Output*   | _A_,_BC: String length | 
 | *Clobbers* | _DE_:                  | 
 
*Action:* Returns the current length of the string being built in the buffer.
 - The length is returned in registers _A_ and _C_.

***Examples:***

```
 call sbufgetlen
 ld   (binlen),bc
```
> Gets the length of the string and stores it in main memory.

***
## sbuff_read_byte

 |            |                    |
 | ---------- | ------------------ |
 | *Input*    | _E_: Buffer offset | 
 | *Output*   | _A_,_C_: Byte read | 
 | *Clobbers* | _DE_               | 
 
*Action:* Reads a byte from the string buffer.
- Register
- 

***Examples:***

` code `
> Explanation

## routine_name

 |            |      |
 | ---------- | ---- |
 | *Input*    | _R_: | 
 |            | _R_: | 
 | *Output*   | _R_: | 
 |            | _R_: | 
 | *Clobbers* | _R_: | 
 
*Action:* 
- 
- 

***Examples:***

` code `
> Explanation

## routine_name

 |            |      |
 | ---------- | ---- |
 | *Input*    | _R_: | 
 |            | _R_: | 
 | *Output*   | _R_: | 
 |            | _R_: | 
 | *Clobbers* | _R_: | 
 
*Action:* 
- 
- 

***Examples:***

` code `
> Explanation

## routine_name

 |            |      |
 | ---------- | ---- |
 | *Input*    | _R_: | 
 |            | _R_: | 
 | *Output*   | _R_: | 
 |            | _R_: | 
 | *Clobbers* | _R_: | 
 
*Action:* 
- 
- 

***Examples:***

` code `
> Explanation
