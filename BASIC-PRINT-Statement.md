# LPRINT

**TYPE:** [BASIC Statement - I/O](BASIC-Statement-and-Function-Types)

**FORMAT:** LPRINT [_variable_][_,/;_ _variable_]...

**Action:** 

The LPRINT statement is used to write data items to an attached
serial printer. It works like the PRINT statement with thr following
exceptions.

- The comma separator uses 9 prinr zones, each 14 characters wide.

- A 132 character logical print line is used. When column 132 is reached, a CR and LF are sent to the printer.

- An LPRINT that does not end with a comma or semicolon sends a CHR$(13) [CR] and CHR$(10) [LF] to the printer when finished. 

The only control character ecognized by LPRINT is CHR$(9) "TAB" Move the cursor to the next tab stop: 0, 8, 16, etc. 

All other characters are passed directly through to the printer.

_EXAMPLES of LPRINT Statement:_

:warning: ***TODO*** :warning:

---