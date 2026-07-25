_ToDo: Add examples of running core or program from file._

# RUN

**TYPE:** _BASIC_ System Statement

**FORMAT:** RUN

**Action:** Executes the BASIC program currently in memory.
 - Execution starts at the first program line.
 - An implied `CLEAR` statement is performed before the program executes.
   - To avoid this use `CONT` or `GOTO` to continue or restart the program.
 - When an `END` statement is executed or the last line of the program has completed, the program stops executing, and BASIC returns to direct mode.
 - When a `STOP` statement is executed, program execution halts, and BASIC prints the word `BREAK` and returns to direct mode.
   - After a `STOP`, program execution may be resumed with `CONT`.
 - When a BASIC error is encountered, program execution halts, and BASIC prints the error description and line number  and returns to direct mode.
   - This can be circumvented using the `ON ERROR GOTO` statement.

<details><summary>Examples:</summary>

```
RUN
```
> Starts program execution starting at the first line.

</details>

**FORMAT:** RUN _line_number_

**Action:** As above, but starts execution at a specific program line.
 - _line_number_ is an integer number specifying the line at which to start executing.
 - `Undefined line number error` occurs if no line with _line_number_ exists.

<details><summary>Examples:</summary>

```
RUN 500
```
> Starts program execution at the line 500.

</details>

**FORMAT:** RUN _filespec_

**Action:** Loads program file and executes program.
 - If the file is a BASIC program, execution starts at the beginning of the program.
 - If the file is a binary executable program, execution starts at the address specified in the file header.
 - In direct mode only, if _filespec_ does not begin with a `"`:
   - _filespec_ is treated as a string literal instead of a string expression.
   - The characters ` ` or `:` or an end of line are treated as terminated.
   - To run a file with a name containing the ` ` character, _filespec_ must begin with the `"` character.
   - To used a string expression in as _filespec_ preceded the expression with `""+`
   - _filespec_ contains the wildcard characters `?` and/or '*':
     - The current directory is searched for files matching _filespec_.
     - The first matching file with one of the following extension is loaded and executed:
       - `.AQEX`
       - `.AQX`
       - `.BAQ`
       - `.BAS`
       - `.CAQ`
       - `.CORE`
       - `.RUN`
     - `Invalid parameter error` results if a path is specified (_filespec_ includes a `/`).
 - `File not found error` results if no file matching _filespec_ is found.

<details><summary>Examples:</summary>

```
RUN run-me.bas
```
>Runs the program `run-me.bas` in the current directory.

```
RUN /demos/plusbasic/mouse.bas
```
>Runs the program `mouse.bas` in the directory `/demos/plusbasic`.


</details>

***
# ARGS

**TYPE:** _plusBASIC v0.21z_ System Function

**FORMAT:** ARGS

**Action:** Returns the number of arguments passed to a program `RUN` from a file.
 - Currently returns `1` after a program file is run.
 - Returns `0` after a `NEW`, `LOAD` of a BASIC program, or hard or soft reset.

<details><summary>Examples:</summary>

```
100 PRINT ARGS

SAVE "/u/args.bas"

RUN /u/args.bas
```

> Prints `/u/args.bas`

</details>

***
# ARGS$

**TYPE:** _plusBASIC v0.21z_ System Function

**FORMAT:** ARGS$(_arg_num_)

**Action:** Returns a `RUN` argument.
 - _arg_num_ is the positional index of the specified argument.
 - `ARGS$(0)` returns the filespec supplied to the `RUN` command.
 - `Illegal quantity error` results if _arg_num_ is less than `0` or greater than or equal to `ARGS` - 1.
 - Passing additional arguments after the program filespec is not yet supported.

<details><summary>Examples:</summary>

```
100 IF ARGS<1 THEN PRINT "No arguments":END
110 FOR I=0 TO ARGS-1
120 PRINT ARGS$(I)
130 NEXT
```

> Prints all arguments of RUN statement.

</details>

