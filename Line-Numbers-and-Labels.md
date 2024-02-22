## Line Numbers

Every **plusBASIC** program line begins with a line number. Line numbers indicate the order in which the program lines are stored in memory and are also used as references for the `GOTO`, `GOSUB`, `LIST`, `RUN`, and `RESTORE` statements. Line numbers must be in the range 0 through 65529. 

## Line Labels

Line labels are an alternate method of referencing lines. A line label must be a the beginning of a line (immediately after the line number) and consists of an underscore `_` followed by zero or more characters and is terminated by either a colon `:` or end of line. Line labels may be of any length and all characters are significant. 

## Tips and Best Practices
* In general, **line numbers** will perform better than **line labels** when running a **plusBASIC** program, but **line labels** are more flexible when writing code, as they don't need to be updated when code moves.
* When coding in a text editor, most programmers find that it's easier to read and write code if line numbers are the same length (four or five digits) so that similar lines of code line up. One approach is to use common code block ranges for different parts of the program. The following is an example rather than a rule:
  * 1000 - 1199 : Program header and system flag setting
  * 1200 - 1499 : Initialization of variables
  * 1500 - 1999 : Setup for routines
  * 2000 - 3999 : Main loop
  * 4000 - 8999 : Program routines
  * 9000 - 9999 : Closeout routines
* Make liberal use of the `REM` statement to make your code more readable, particularly when `GOSUB` or `GOTO` are used with **labels**:
```
2000 _timer
2001 REM Timer subroutine to count jiffies
2100 REM Do timer stuff here
2199 RETURN
```
* Tokenized **plusBASIC** (.BAQ) files load more quickly than ASCII **plusBASIC** (.BAS) files, but ASCII **plusBASIC** files can be directly edited with a text editor.
  * By default, the system saves **plusBASIC** files as tokenized (.BAQ) files.
  * You can override this by saving your files with the optional `ASC` parameter, `SAVE "filename", ASC` to make editing easier at the expense of slower loading.
  * You can update your autoexec file in the root of the SD card to ALWAYS save **plusBASIC** in ASCII mode by adding a line `SET SAVE ASC ON`. By default when the system boots, it is set to `SET SAVE ASC OFF`.

