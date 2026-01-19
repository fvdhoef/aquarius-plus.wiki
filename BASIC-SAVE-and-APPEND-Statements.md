# SAVE

**TYPE:** _USB BASIC_ disk statement

**FORMAT:** SAVE *filespec*

**Action:** Saves tokenized BASIC program in BAQ format.
 - *filespec* is a string expression containing an optional path and the full file name.
 
<details><summary>Examples</summary>

` SAVE "demo.baq" `
> Saves BASIC program file `demo.baq` from memory into current directory.

` SAVE "/subdir/prog.baq" `
> Saves BASIC program file `prog.baq` from memory into subdirectory `subdir`.

` SAVE "/main.baq" `
> Saves BASIC program file `main.baq` from memory into root directory.

</details>

_**plusBASIC v0.18x enhancement**_

**FORMAT:** SAVE *filespec* , ASC

**Action:** As above, but saves untokenized BASIC program to ASCII text file.
 
<details><summary>Examples</summary>

` SAVE "source.bas",ASC `
> De-tokenizes BASIC program from memory and saves to ASCII file `source.bas` in current directory.

</details>

**FORMAT:** SAVE *filespec* , CAQ

**Action:** As above, but saves program in BAQ format even if [`SET SAVE ASCII ON`](#set-save) is active.
 
<details><summary>Examples</summary>

` SAVE "source.baq",CAQ `

</details>

**FORMAT:** SAVE *filespec* , BIN

**Action:** As above, but saves program as tokenized file without CAQ header.
 
<details><summary>Examples</summary>

` SAVE "source.baq",BIN `

</details>

***

**FORMAT:** SAVE *filespec* , \* *num_array*

**Action:** Saves a BASIC numeric array to a file.
 - *filespec* is a string expression containing an optional path and the full file name.
 - *num_array* is a numeric array variable name with no subscripts.
   - The array must be **explicitly declared** with a DIM statement before saving it.
   - A numeric array contains binary data with a length of 4 times the total number of elements bytes.
 
<details><summary>Examples</summary>

```
DIM A(99)
SAVE "data.arry",*A
```
> Saves contents of numeric array `A()` from memory to file `data.arry`.

   - A string array is saved as a series of one byte string lengths each followed by the string text (if any).

</details>

_**plusBASIC v0.27v enhancement**_

**FORMAT:** SAVE *filespec* , \* *str_array*

**Action:** Saves a BASIC string array to a binary file.
 - *filespec* is a string expression containing an optional path and the full file name.
 - *str_array* is a string array variable name with no subscripts.
   - The array must be **explicitly declared** with a DIM statement before saving it.
   - A string array is saved as a series of one byte string lengths each followed by the string text (if any).
   - Type mismatch error results if *arrayvar* is not a string array.

<details><summary>Examples</summary>

```
DIM G$(2,12)
SAVE "text.arry",*G$
```
>  Saves contents of string array `G$()` from memory to file `text.arry`.

</details>

_**plusBASIC v0.27i enhancement**_

**FORMAT:** SAVE *filespec* , \* *arrayvar*, ASC

**Action:** As above but saves a string array as an ASCII file.
  - The lines in the file are delimited with carriage return followed by line feed.

_**plusBASIC v0.27q enhancement**_

**FORMAT:** SAVE *filespec* , \* *arrayvar*, ASCX

**Action:** As above but saves a string array as a Unix ASCII file.
  - The lines in the file are delimited with line feed.

_**plusBASIC v0.27q enhancement**_

**FORMAT:** APPEND *filespec* , \* *str_array*

**Action:** As `SAVE` but appends string array to binary file.

**FORMAT:** APPEND *filespec* , \* *str_array*, ASC

**Action:** As `SAVE` but appends string array to ASCII file.

**FORMAT:** APPEND *filespec* , \* *str_array*

**Action:** As `SAVE` but appends string array to Unix ASCII file.

***
**FORMAT:** SAVE *filespec* , \^ *stringvar*

**Action:** Writes the contents of the specified string variable to a file.
 - *filespec* is a string expression containing an optional path and the full file name.
 - *stringvar* is the string variable name.

_**plusBASIC v0.22y enhancement**_

**FORMAT:** APPEND *filespec* , \^ *stringvar*

**Action:** As above but appends the contents of the string variable to the end of the file.

***
**FORMAT:** SAVE *filespec* , *address*, *length*

**Action:** Saves contents of memory to a binary file.
 - *filespec* is a string expression containing an optional path and the full file name.
 - *address* is the starting location in memory that the file will be saved from.
 - *length* is the number of bytes to save.

<details><summary>Examples</summary>

```
SAVE "vars.bin",DEEK($38D6),DEEK($38D8)-DEEK($38D6)
```

> Saves the the BASIC programs simple variables to a binary file named `vars.bin`.

</details>

_plusBASIC v0.27q enhancement_

**FORMAT:** APPEND *filespec* , *address*, *length*

**Action:**  As above but appends the contents of memory to the end of the binary file.

***
**FORMAT:** SAVE *filespec* , @*page* , *address*, *length*

**Action:** Saves paged memory to a file.
 - *filespec* is a string expression containing an optional path and the full file name.
 - *page* is a number in the range 0 through 255 that specified the memory page to save the file from.
 - *address* is a number in the range 0 through 16383 that specified the starting address in the page.
 - *length* is the number of bytes to save.

_plusBASIC v0.27q enhancement_

**FORMAT:** APPEND *filespec* , @*page* , *address*, *length*

**Action:** As above, but appends contents of paged memory to end of file.

***
**FORMAT:** SAVE *filespec* , !*ext_addr*

**Action:** As above, but saves paged memory to a file.
 - *ext_addr* is a number in the range 0 through 524288 that specified the starting address in paged memory.
 - *length* is the number of bytes to save.

_plusBASIC v0.27q enhancement_

**FORMAT:** APPEND *filespec* , !*ext_addr*

**Action:** As above, but appends contents of paged memory to end of file.

***
# SET SAVE ASC

**TYPE:** _plusBASIC_ system statement_

***

**FORMAT:** SET SAVE ASC ON

**Action:** Causes SAVE to always save BASIC programs as ASCII format.
  - Programs will be SAVEd in ASCII format even if `,ASC` does not follow the filename.

**FORMAT:** SET SAVE ASC OFF

**Action:** Causes SAVE to save BASIC programs in ASCII format only when specified.
  - Programs will be SAVEd in ASCII format only if `,ASC` follows the filename.
  - This is the setting when BASIC starts up.
