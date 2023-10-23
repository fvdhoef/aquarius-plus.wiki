# LOAD CHRSET

**TYPE:** _plusBASIC_ disk statement

***

**FORMAT:** LOAD CHARSET *filespec*

**Action:** Loads a binary character ROM file into the character RAM buffer.
 - *filespec* is a string expression containing an optional path and the full file name.
 - The character ROM file must be exactly 2 kilobytes (2048 bytes) long.
 - The loaded character set is not copied into character RAM, so it will not be immediately activated.
   - To activate it, use the command `USE CHRSET 2`

***Example:***

``` 
LOAD "custchars.chr" 
USE CHRSET 2
```
> Loads the character ROM file `custchars.chr` into the character RAM buffer and copies it to character RAM.
