# ABS

**TYPE:** [_BASIC_ Numeric Function](BASIC-Statement-and-Function-Types)

**FORMAT:** ABS(_number_)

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

**TYPE:** [_Extended BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** ATN(_number_)

**Action:** Returns the [arc tangent](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions) of the numeric _float_ argument.
  - _float_ is floating number to be evaluated.


***Examples:***

    PRINT ATN(1)

> Prints ~π/4 ( replace with actual value returned from AQ+ )~

---

# COS

**TYPE:** [_BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** COS(_number_)

**Action:** 

This mathematical function calculates the [cosine](https://en.wikipedia.org/wiki/Sine_and_cosine) of the number,
where the number is an angle in radians.

***Examples:***

```
10 PRINT COS(0)
20 X = COS( Y * 3.14159 / 180 ) : REM CONVERT DEGREES TO RADIANS
```

---

# EXP

**TYPE:** [_BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** EXP(_number_)

**Action:** 

This mathematical function calculates the [constant e
(2.71828)](https://en.wikipedia.org/wiki/E_(mathematical_constant))
raised to the power of the number given. A values greater
than approximately 87.33655 cause an [Overflow Error](plusBASIC-Error-Messages) to occur.

***EXAMPLES of EXP Function:***

```
10 PRINT EXP ( 1 )
20 X = Y * EXP ( Z * Q )
```

---

# INT

**TYPE:** [_BASIC_ Integer Function](BASIC-Statement-and-Function-Types)

**FORMAT:** INT(_numeric_)

**Action:** Returns the integer value of the expression. If the expression is positive, the fractional part is left off. If the expression is negative, any fraction causes the next lower integer to be returned.


_EXAMPLES of INT Function:_


`A = INT(A+.5)`

Round A to nearest whole number

`120 PRINT INT(99.4343), INT(-12.34)`

Prints  `99` and `-13`

---

# LOG

**TYPE:** [_BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** LOG(_numeric_)

**Action:** 

Returns the [natural logarithm](https://en.wikipedia.org/wiki/Natural_logarithm) (log to the base of e) of the
argument. If the value of the argument is zero or negative the BASIC
error message [?ILLEGAL QUANTITY](plusBASIC-Error-Messages) will occur.


***EXAMPLES of LOG Function:***

```
25 PRINT LOG(45/7)
   1.86075
```


Calculates the LOG of ARG to the base 10 :
`10 NUM=LOG(ARG)/LOG(10)`  

---

# SGN

**TYPE:** [_BASIC_ Integer Function](BASIC-Statement-and-Function-Types)

**FORMAT:** SGN(_numeric_)

**Action:** 

SGN gives you an integer value depending upon the sign of the _numeric_ argument. If the argument is positive the result is 1, if zero
the result is also 0, if negative the result is -1.

***EXAMPLES of SGN Function:***

Jump to 100 if DV=negative, 200 if DV=0, 300 if DV=positive:

`90 ON SGN(DV)+2 GOTO 100, 200, 300`

---

# SIN

**TYPE:** [_BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** SIN(_numeric_)

**Action:** 

SIN gives you the [sine](https://en.wikipedia.org/wiki/Sine_and_cosine) of the _numeric_ argument, in [radians](https://en.wikipedia.org/wiki/Radian).  The value of `COS(X)` is equal to `SIN(x+3.14159265/2)`.

***EXAMPLES of SIN Function:***

```
235 AA=SIN(1.5):PRINT AA
.997494987
```

---


# SQR

**TYPE:** [_BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** SQR(_numeric_)

**Action:** 

SQR gives you the value of the square root of the _numeric_ argument. The value of the argument must not be negative, or the BASIC
error message [?ILLEGAL QUANTITY](plusBASIC-Error-Messages) will happen.

***EXAMPLES of SQR Function:***

```
FOR J = 2 TO 5: PRINT J*5, SQR(J*5): NEXT

10   3.16227766
15   3.87298335
20   4.47213595
25   5

READY
```

---

# TAN

**TYPE:** [BASIC Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** TAN(_numeric_)

**Action:** 

Returns the [tangent](https://en.wikipedia.org/wiki/Tangent) of the value of the _numeric_ expression in [radians](https://en.wikipedia.org/wiki/Radian). If the `TAN` function overflows, the BASIC error message [?DIVISION BY ZERO](plusBASIC-Error-Messages) is displayed.

_EXAMPLE of TAN Function:_

`10 XX=.785398163: YY=TAN(XX):PRINT YY`

---