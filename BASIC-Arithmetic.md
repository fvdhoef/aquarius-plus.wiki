# ABS

**TYPE:** [_BASIC_ arithmetic function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** ABS ( _expr_ )

**Action:** Returns the [absolute value](https://en.wikipedia.org/wiki/Absolute_value) of a number (the number alone, without a plus or minus sign).  The value returned is always positive.
  - _expr_ is the numeric expression to be evaluated.


***Examples:***

    PRINT ABS(-1)
> Prints `1` the absolute value of -1.

    X=ABS(-65)
    PRINT X
> Prints `65` the absolute value of -65.

    Y=ABS(-18+X)
    PRINT Y
> Prints `83` the absolute value of the sum of the variable X from the previous example and the numeric literal -18.

---

# ATN

**TYPE:** [_BASIC_ arithmetic function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** ATN ( _expr_ )

**Action:** Returns the [arc tangent](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions) of the numeric _expr_ argument.
  - _expr_ is the numeric expression to be evaluated.


***Examples:***

    PRINT ATN(1)

> Prints ~π/4 ( replace with actual value returned from AQ+ )~
