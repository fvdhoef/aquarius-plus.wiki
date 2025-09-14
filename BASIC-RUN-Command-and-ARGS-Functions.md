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

