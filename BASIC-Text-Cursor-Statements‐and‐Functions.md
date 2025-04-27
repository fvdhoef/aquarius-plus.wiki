# CURSOROFFSET

**TYPE:** _plusBASIC v0.26_ screen function](BASIC-Statement-and-Function-Types)

**FORMAT:** CURSOROFFSET

**Action:** Returns the offset in Screen RAM corresponding to the position of the cursor in the active text screen.
  - Returns a number in the range 41 through 999 for a 40-column screen, and 41 through 1999 for the 80-column screen.

<details><summary>Examples</summary>

```
LOCATE 7,9:PRINT CURSOR OFFSET
```
> Prints `407` at relative line 9 and column 7 of the text screen.

</details>

***
# CURSORX

**TYPE:** _plusBASIC v0.26_ screen function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** CURSORX

**Action:** Returns the column number of the cursor in the active text screen.
  - Returns a number in the range 1 through 39 for a 40-column screen, and 1 through 79 for the 80-column screen.

<details><summary>Examples</summary>

```
LOCATE 9,11:PRINT CURSORX
```
> Prints `9` at relative line 11 and column 9 of the text screen.

</details>

***
