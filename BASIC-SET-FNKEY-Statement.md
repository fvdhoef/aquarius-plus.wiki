# SET FNKEY

**TYPE:** [_plusBASIC_ system statement](BASIC-Statement-and-Function-Types)

***

**FORMAT:** SET FNKEY _key_ TO _keydef_

**Action:** Sets the text to be autotyped when a function key is pressed in direct mode.
 - _key_ is the function key number in the range 1 through 16.
 - _keydef_ is a string containing the characters to be autotyped.

***Examples:***

` SET FNKEY 1 TO "LIST " `
> Causes the F1 key to autotype `LIST `

` SET FNKEY 5 TO \"RUN\0D" `
> Causes the F5 key to autotype `RUN` and the **Enter** key
