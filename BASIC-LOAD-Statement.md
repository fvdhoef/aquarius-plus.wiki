# LOAD

**TYPE:** _USB BASIC_ disk statement

***

**FORMAT:** LOAD *filespec*

**Action:** Loads tokenized BASIC program in CAQ format from SD card.
 - *filespec* is a string expression containing an optional path and the full file name.
 - `?Bad file` results if file is not a BASIC program in CAQ format.
 
***Examples:***

` LOAD "demo.baq" `
> Loads BASIC program file `demo.baq` in current directory into memory.

` LOAD "/subdir/prog.baq" `
> Loads BASIC program file `prog.baq` in subdirectory `subdir` into memory.

` LOAD "/main.baq" `
> Loads BASIC program file `main.baq` in root directory into memory.

***

**FORMAT:** LOAD *filespec* , ASC

**Action:** Reads and tokenizes BASIC program from ASCII file on SD card.
 - *filespec* is a string expression containing an optional path and the full file name.
 - The file must be a text file containing a BASIC program in ASCII format.
   - Blank lines are allowed.
   - All non-blank lines must start with a line number.
   - Line numbers must be in consecutive order, and no duplicate line numbers are allowed.
 
***Examples***

` LOAD "source.bas",ASC `
> Tokenizes ASCII file `source.bas` in current directory into BASIC program in memory.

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

***
**FORMAT:** LOAD *filespec* , *address*

**Action:** Loads contents of binary file on SD card into memory.
 - *filespec* is a string expression containing an optional path and the full file name.
 - *address* is the starting location in memory that the file will be loaded to.
 - Error 50, `File not found` results if the file does not exist. (as of v0.17f)

***Example:***
` LOAD "capture.scr",12288 `
> Loads the file `capture.scr` into SCREEN RAM.

***
**FORMAT:** LOAD *filespec* , @*page* , *address*

**Action:** As above, but loads the file into paged memory.
 - *page* is a number in the range 0 through 255 that specified the memory page to load the file into.
 - *address* is a number in the range 0 through 16383 that specified the starting address in the page.
 - The load rolls over to the next page(s) as needed. 
 - Error 5, `Illegal quantity` results if either *page* or *address* is not within it's respective range, or if the specified range is not RAM.
 - Error 6, `Overflow` results if the file overflows the end of page 20, 21, or 63.
 - Error 50, `File not found` results if the file does not exist. (as of v0.17f)
