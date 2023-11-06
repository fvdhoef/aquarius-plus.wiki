# LOAD CHRSET

**TYPE:** _plusBASIC_ disk statement

***

**FORMAT:** LOAD CHARSET *filespec*

**Action:** Loads a binary character ROM file.
 - *filespec* is a string expression containing an optional path and the full file name.
 - The character ROM file must be exactly 2 kilobytes (2048 bytes) long.
 - The loaded character set is first loaded into the character set buffer, then copied to character RAM.
 - Error 50, `File not found error` results if the file does not exist. _(as of v0.17f)_

***Example:***

``` 
LOAD "custchars.chr" 
USE CHRSET 0
USE CHRSET 2
```
> Loads the character ROM file `custchars.chr` into the character RAM buffer and copies it to character RAM, copies the ATASCII character set into character RAM, then copies the loaded character set back into character RAM. 
