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

**FORMAT:** LOAD *filespec* , @ *page*, *address*

**Action:** Loads contents of binary file on SD card into memory in specified RAM page.
 - *filespec* is a string expression containing an optional path and the full file name.
 - *page* is the RAM page to load the file contents into.
   - Valid pages are 20 (Video RAM), 21 (Character RAM), and 32 through 63.
   - Pages 32 through 39 are reserved for use by BASIC and should not be loaded into.
 - *address* is the starting location in memory that the file will be loaded to.
 - If the loaded data extends beyond the end of a page, the load will rollover to the beginning of the following page.
   - `Overflow` results if the data extends beyond the end of page 20, 21, or 63.

***Example:***
` LOAD "bitmap.bin",@20,0 `
> Loads the file `bitmap.bmp1` into the Video RAM page.
