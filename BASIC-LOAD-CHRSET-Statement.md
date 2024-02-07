# LOAD CHRSET

**TYPE:** _plusBASIC_ disk statement

***

**FORMAT:** LOAD CHARSET *filespec*

**Action:** Loads a binary character ROM file.
 - *filespec* is a string expression containing an optional path and the full file name.
 - The character ROM file must be exactly 2 kilobytes (2048 bytes) long.
   - It is loaded into the alternate character set buffer but not into character RAM.
 - Error 50, `File not found` results if the file does not exist. (as of v0.17f)

***Example:***

``` 
LOAD "custchars.chr" 
USE CHRSET 1
```
> Loads the character ROM file `custchars.chr` into the alternate character set buffer, then copies the alternate character set buffer into character RAM.
