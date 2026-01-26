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

# GOSUB

**TYPE:** _BASIC_ Flow Control Statement

**FORMAT:** GOSUB _line_number_ 

**FORMAT:** GOSUB _label_ 


**Action:** 

This is a specialized form of the `GOTO` statement, with one important difference: `GOSUB` remembers where it came from. When the
`RETURN` statement (different from the `RETURN` key on the keyboard) is reached in the program, the program jumps back to the statement
immediately following the original `GOSUB` statement.

The major use of a subroutine (`GOSUB` really means GO to a SUBroutine) is when a small section of program is used by different sections of the program. By using subroutines rather than repeating the same lines over and over at different places in the program, you can save lots of program space. In this way, `GOSUB` is similar to `DEF FN`. `DEF FN` lets you save space when using a formula, while GOSUB saves space when using a several-line routine. Here is an inefficient program that doesn't use `GOSUB`:

_EXAMPLES of GOSUB Statement:_

```
100 PRINT "THIS PROGRAM PRINTS"
110 FOR L = 1 TO 500:NEXT
120 PRINT "SLOWLY ON THE SCREEN"
130 FOR L = 1 TO 500:NEXT
140 PRINT "USING A SIMPLE LOOP"
150 FOR L = 1 TO 500:NEXT
160 PRINT "AS A TIME DELAY."
170 FOR L = 1 TO 500:NEXT
```

Here is the same program using GOSUB:

```
100 PRINT "THIS PROGRAM PRINTS"
110 GOSUB 200
120 PRINT "SLOWLY ON THE SCREEN"
130 GOSUB 200
140 PRINT "USING A SIMPLE LOOP"
150 GOSUB 200
160 PRINT "AS A TIME DELAY."
170 GOSUB 200
180 END
200 FOR L = 1 TO 500 NEXT
210 RETURN
```

Each time the program executes a `GOSUB`, 5 bytes (including a `GOSUB` token, the line number, and the position in the program line are saved in a special area called the "stack," which takes up :warning: *FIGURE THIS OUT* :warning: bytes of your memory. This limits the amount of data that can be stored in the stack. Therefore, the number of subroutine return addresses that can be stored is limited, and care should be taken to make sure every `GOSUB` hits the corresponding `RETURN`, or else you'll run out of memory even though you have plenty of bytes free.

