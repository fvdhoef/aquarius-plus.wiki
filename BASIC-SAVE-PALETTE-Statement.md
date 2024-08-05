# SAVE PALETTE

**TYPE:** [_plusBASIC_ disk statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** SAVE PALETTE *palette* , *filespec*

**Action:** Reads palette and writes definition to SD card.
 - *palette* is the palette to write to SD card (see [SET PALETTE](BASIC-SET-PALETTE-Statement)).
 - *filespec* is a string expression containing an optional path and the full file name.

***Example:***

``` 
SAVE PALETTE 0,"default.pal" 
```
> Writes palette 0 definition to file `grayscale.pal`.
