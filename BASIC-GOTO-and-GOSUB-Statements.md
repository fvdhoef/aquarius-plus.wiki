# GOTO

**TYPE:** _BASIC_ Flow Control Statement

**FORMAT:** GOTO _line_spec_ 

**Action:**  Transfers execution of program to specified line.
 - _line_spec_ is either a line number or line label.
 - Error 8, _Undefined line number_ results if the specified line number does not exist.
 - Error 25, _Undefined line label_ results if the specified line label does not exist.
 - When `GOTO` is executed from direct mode, the program in memory is executed starting at the specified line number.
   - Variables, arrays, string definitions, and error traps are preserved.

:warning: It is possible to create loops with `GOTO` that will never end. The simplest example of this is a line that jumps to itself, like `10 GOTO 10`.  These loops can be stopped using the `Esc` key or `Ctrl-C` combination on the keyboard.

<details><summary>Examples:</summary>

```
GOTO 110
```
>Starts execution of program at line 110.

```
100 R=INT(RND(1)*10)
110 PRINT R
120 IF R THEN GOTO 100
---
> Prints random integers in the range `0` to `9`, stopping when a `0` is encountered.

</details>
