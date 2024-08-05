# ABS

**TYPE:** [_BASIC_ arithmetic function](https://github.com/fvdhoef/aquarius-plus/wiki/BASIC-Statement-and-Function-Types)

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

