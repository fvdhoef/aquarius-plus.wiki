# PLAY PT3
**TYPE:** _BASIC_ System statement
***

**FORMAT:** PLAY PT3

**Action:** The PLAY PT3 statement is used to play PT3 music files in the background while other plusBASIC commands continue to execute (asynchronously). 
 - _@page_ is a number in the range 0 through 255 that specified the memory page on which the sample data resides.
 - _address_ is a number in the range 0 through 16383 that specified the starting address of the sample data.

**Notes:**
* Due to the interrupt management needed, the PLAY PT3 command only supports 3-voice songs.
* Music is played on the FIRST virtual AY-3-8910 (PSG1). PSG2 is still available for additional AY calls, but performance will be heavily degraded.

***Examples of PLAY PT3 Statements:***

` LOAD PT3 "songfile.pt3" `

> Stops the currently playing PT3 (if applicable), and loads the file "songfile.pt3" into memory.

` PLAY PT3 `

> Plays the currently loaded PT3 song file asynchronously (in the background) as other plusBASIC commands are processed.

` STOP PT3 `

> Stops and "rewinds" the currently loaded and playing PT3 file to the beginning.

` PAUSE PT3 `

> Pauses the currently loaded and playing PT3 file.

` RESUME PT3 `

> Resumes playing of the currently loaded PT3 file from the point at which is was previously paused.


