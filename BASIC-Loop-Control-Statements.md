# FOR 

**TYPE:** _BASIC_ Loop Control Statement

**FORMAT:** FOR _counter_ = _start_ TO _limit_ { STEP _increment_ }

**Action:** Initiates a loop using a counter variable.
  - _counter_ is a numeric simple variable which is used as the counter.
    - The value of this variable can be changed dynamically inside the loop.
  - _start_ is a floating point number specifying the initial value of _counter_.
  - _limit_ is a floating point number specifying the final value of _counter_.
  - _Type mismatch error_ results if _counter_ is a string variable.
  - _Syntax error_ results if _counter_ is an indexed array element.
  - _increment_ is a floating point number specifying the value to add to the counter each iteration of the loop.
    - If the `STEP` clause is omitted, the increment value defaults to 1.
  - _start_, _limit_, and _increment_ are set by the `FOR` statement and cannot be changed within the loop.
  - The counter variable, and _start_, _limit_, and _increment_ values are pushed on to the machine stack.

# NEXT

**FORMAT:** NEXT { _counter_ }

**TYPE:** _BASIC_ Loop Control Statement

**Action:** Updates a `FOR` loop counter variable and conditionally branches to the beginning of the loop.
  - _counter_ is the counter variable specified in the matching `FOR` statement.
    - If _counter_ is not specified, the counter variable of the innermost `FOR` loop is used.
  - The counter variable is set to its current value plus the _increment_ value specified in the `FOR` statement.
  - Program execution transfers to the statement immediately following the matching `FOR` under one of the following conditions:
    - _increment_ is positive or `0` and the updated value of _counter_ is greater than or equal to `FOR` statements _limit_ value.
    - _increment_ is negative and the updated value of _counter_ is less than or equal to `FOR` statements _limit_ value.
  - If program execution is not transferred:
    - The `FOR` loop is terminated by removing it from the stack.
    - Execution continues with the statement following the `NEXT` statement.

**Notes:**
  - A `FOR` loop always executes at least once.
  - An arbitrary number of `FOR` and `REPEAT` loops may be nested within each other.
  - If `RETURN` is executed inside a `GOSUB`ed subroutine:
    - All `FOR` loops within that subroutine will be discarded.
    - Program execution is transferred to the statement immediately following the corresponding `GOSUB`.

<details><summary>Examples of FOR/NEXT</summary>

```
100 FOR L = 1 TO 10
110 PRINT L;
120 NEXT
130 PRINT
140 PRINT L
```

> Prints the following to the screen:
```
 1 2 3 4 5 6 7 8 9 10`
 11`
```
---

```
100 FOR I=32 TO 126 STEP 16
110 FOR J=I TO I+15 
120 IF J<127 THEN PRINT CHR$(J);
130 NEXT J
140 PRINT
150 NEXT I
```

> Prints the following to the screen:
```
 !"#$%&'()*+,-./
0123456789:;<=>?
@ABCDEFGHIJKLMNO
PQRSTUVWXYZ[\]^_
`abcdefghijklmno
pqrstuvwxyz{|}~ 
```

</details>

---
# REPEAT

**FORMAT:** REPEAT

**Action:** Initiates a conditional loop.
  - A `REPEAT` control structure is pushed onto the machine stack.

# LOOP

**FORMAT:** LOOP

**Action:** Unconditionally transfers program execution to the statement after the most recently executed `REPEAT`.
  - The `REPEAT` control structure remains on the stack.

# UNTIL

**FORMAT:** UNTIL _expression_

**Action:** Conditionally transfers program execution to the statement after the most recently executed `REPEAT`.
  - If _expression_ evaluates to `0`:
    - Program execution is transferred to the statement after the most recently executed `REPEAT`.
    - The `REPEAT` control structure remains on the stack.
  - If _expression_ does not evaluate to `0`:
    - The `REPEAT` control structure is popped off of the machine stack.
    - Program execution continues with the statement immediately following the `UNTIL` statement.

# END REPEAT

**Action:** Unconditionally terminates a `REPEAT` loop.
  - The `REPEAT` control structure is popped off of the machine stack.
  - Program execution continues with the statement immediately following the `END REPEAT` statement.

**Notes:**
  - A `FOR` loop always executes at least once.

<details><summary>Examples of REPEAT/LOOP/UNTIL/END REPEAT</summary>

</details>
