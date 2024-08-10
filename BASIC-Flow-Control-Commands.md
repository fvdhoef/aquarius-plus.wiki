[ insert descriptive overview  of basic flow control mechanisms ]

# CONT

**TYPE:** [BASIC flow control command](BASIC-Statement-and-Function-Types)

---

**FORMAT:** CONT

**Action:** 
This command re-starts the execution of a program which was
halted by a STOP or END statement or the <RUN/STOP> key being pressed.
The program will re-start at the exact place from which it left off.

While the program is stopped, the user can inspect or change any
variables or look at the program. When debugging or examining a program,
STOP statements can be placed at strategic locations to allow examination
of variables and to check the flow of the program.

The [?CN](plusBASIC-Error-Messages) error message will result from editing the program or if
the program halted due to an error, or if you caused an error before
typing CONT to re-start the program.

_Examples:_

```
10 PI=0:C=1
20 PI=PI+4/C-4/(C+2)
30 PRINT PI
40 C=C+4:GOTO 20
```

This program calculates the value of PI. RUN this program, and after
a short while hit the <RUN/STOP> key. You will see the display:
               
  `BREAK IN 20`  *NOTE: Might be different number.*

Type the command PRINT C to see how far the Aquarius has gotten.
Then use CONT to resume from where the Aquarius left off.

---

[ insert descriptive overview  of basic flow control mechanisms ]

# CONT

**TYPE:** [BASIC flow control command](BASIC-Statement-and-Function-Types)

---

**FORMAT:** END

**Action:** 

Action: This finishes a program's execution and displays the `Ok`
message, returning control to the person operating the computer. There
may be any number of `END` statements within a program. While it is not
necessary to include any `END` statements at all, it is recommended that
a program does conclude with one, rather than just running out of lines.

The `END` statement is similar to the `STOP` statement. The only difference
is that STOP causes the computer to display the message `BREAK IN LINE XX`
and `END` just displays `Ok`. Both statements allow the computer to resume
execution by typing the CONT command.

_EXAMPLES of END Statement:_

```
10 PRINT"DO YOU REALLY WANT TO RUN THIS PROGRAM"
20 INPUT A$
30 IF A$ = "NO" THEN END
40 REM REST OF PROGRAM . . .
999 END
```

---