# LOAD

**TYPE:** _USB BASIC_ typeof [statement|function]

***

**FORMAT:** LOAD *filespec*

**Action:** Loads BASIC program from SD card.
 - *filespec* is a string expression containing an optional path and the full file name.
 - `?Bad file` results if file is not a BASIC program in CAQ format.
 
***Examples:***
` LOAD "demo.bas" `
> Loads BASIC program file `demo.bas` in current directory into memory.

` LOAD "/subdir/prog.bas" `
> Loads BASIC program file `prog.bas` in subdirectory `subdir` into memory.

` LOAD "/main.bas" `
> Loads BASIC program file `main.bas` in root directory into memory.

***

**FORMAT:** LOAD *filespec* , * *arrayvar*

**Action:** Loads file from SD card into BASIC array.
 - *filespec* is a string expression containing an optional path and the full file name.
 - *arrayvar* is the array variable name with no subscripts.
   - The array must be a numeric array. 
     - `Type mismatch` results if a string array is specified/
     - The array must be explicitly declared with a DIM statement before loading into it.
     - An array contains binary data with a length of 4 times the total number of elements bytes.
     - A file containing too much array data will be truncated to fit in the array.
 - `?Bad file` results if file is not array data in CAQ format.
 
***Example:***
```
DIM A[99]
LOAD "data.caq",*A
```
> Loads contents of array file `data.caq` into array A[].

**FORMAT:** LOAD *filespec* , *address*

**Action:** Loads contents of binary file on SD card into memory.
 - *filespec* is a string expression containing an optional path and the full file name.
 - *address* is the starting location in memory that the file will be loaded to.

***Example:***
` LOAD "capture.scr",12288 `
> Loads the file `capture.scr` into SCREEN RAM.

***
_plusBASIC enhancement_

**FORMAT:** LOAD CHARSET *filespec*

**Action:** Loads a binary character ROM file into the character RAM buffer.
 - *filespec* is a string expression containing an optional path and the full file name.
 - The character ROM file must be exactly 2 kilobytes (2048 bytes) long.
 - The buffered character set can be copied into character RAM with `USE CHRSET 2`.

***Example:***

``` 
LOAD "custchars.chr" 
USE CHRSET 2
```
> Loads the character ROM file `custchars.chr` into the character RAM buffer and copies it to character RAM.
