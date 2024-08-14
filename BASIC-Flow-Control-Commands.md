[ insert descriptive overview  of basic flow control mechanisms ]

***

# CONT

**TYPE:** [BASIC Command - Flow Control](BASIC-Statement-and-Function-Types)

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

# END

**TYPE:** [BASIC Statement - Flow Control](BASIC-Statement-and-Function-Types)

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


# FOR ... TO ... [STEP] ...

**TYPE:** [BASIC Statement - Flow Control](BASIC-Statement-and-Function-Types)

**FORMAT:** FOR _variable_ = _start_ TO _limit_ [ STEP _increment_ ]

**Action:** 

Action: This is a special BASIC statement that lets you easily use a
variable as a counter. You must specify certain parameters: the
floating-point variable name, its starting value, the limit of the count,
and how much to add during each cycle.

Here is a simple BASIC program that counts from 1 to 10, PRINTing
each number and ENDing when complete, and using no FOR statements:

```
100 L = 1
110 PRINT L
120 L = 1 + 1
130 IF L <= 10 THEN 110
140 END
```

Using the FOR statement, here is the same program:

```
100 FOR L = 1 TO 10
110 PRINT L
120 NEXT L
130 END
```

As you can see, the program is shorter and easier to understand using
the FOR statement.

When the FOR statement is executed, several operations take place.
The _start_ value is placed in the _variable_ being used in the
counter. In the example above, a I is placed in L.

When the NEXT statement is reached, the _increment_ value is added to
the _variable_. If a STEP was not included, the _increment_ is set to
+ 1. The first time the program above hits line 120, 1 is added to L,
so the new value of L is 2.

Now the value in the _variable_ is compared to the _limit_. If the
_limit_ has not been reached yet, the program G0es TO the line after
the original FOR statement. In this case, the value of 2 in L is less
than the limit of 10, so it GOes TO line 110.

Eventually, the value of _limit_ is exceeded by the _variable_. At
that time, the loop is concluded and the program continues with the line
following the NEXT statement. In our example, the value of L reaches
11, which exceeds the limit of 10, and the program goes on with line
130.

When the value of _increment_ is positive, the _variable_ must
exceed the _limit_, and when it is negative it must become less than
the _limit_.

NOTE: A loop always executes at least once.

_EXAMPLES of FOR...TO...STEP... Statement:_


`100 FOR L = 100 TO 0 STEP -1`

`100 FOR L = PI TO 6* {pi} STEP .01`

`100 FOR AA = 3 TO 3`

---
