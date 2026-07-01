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



Here is a simple BASIC program that counts from 1 to 10, PRINTing each number and ENDing when complete, and using no `FOR` statements:

```
100 L = 1
110 PRINT L
120 L = 1 + 1
130 IF L <= 10 THEN 110
140 END
```

Using the `FOR` statement, here is the same program:

```
100 FOR L = 1 TO 10
110 PRINT L
120 NEXT L
130 END
```

As you can see, the program is shorter and easier to understand using the `FOR` statement.

When the `FOR` statement is executed, several operations take place. The _start_ value is placed in the _variable_ being used in the
counter. In the example above, a I is placed in L.

When the `NEXT` statement is reached, the _increment_ value is added to the _variable_. If a `STEP` was not included, the _increment_ is set to +1.   The first time the program above hits line 120, 1 is added to L, so the new value of L is 2.

Now the value in the _variable_ is compared to the _limit_. If the _limit_ has not been reached yet, the program G0es TO the line after
the original FOR statement. In this case, the value of 2 in L is less than the limit of 10, so it GOes TO line 110.

Eventually, the value of _limit_ is exceeded by the _variable_. At that time, the loop is concluded and the program continues with the line
following the `NEXT` statement. In our example, the value of L reaches 11, which exceeds the limit of 10, and the program goes on with line
130.

When the value of _increment_ is positive, the _variable_ must exceed the _limit_, and when it is negative it must become less than the _limit_.

NOTE: A loop always executes at least once.

_EXAMPLES of FOR...TO...STEP... Statement:_

`100 FOR L = 100 TO 0 STEP -1`

`100 FOR L = PI TO 6* {pi} STEP .01`

`100 FOR AA = 3 TO 3`

