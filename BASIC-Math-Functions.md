# ABS

**TYPE:** [_BASIC_ Numeric Function](BASIC-Statement-and-Function-Types)

**FORMAT:** ABS(_number_)

**Action:** Returns the [absolute value](https://en.wikipedia.org/wiki/Absolute_value) of a number (the number alone, without a plus or minus sign).  The value returned is always positive.
  - _expr_ is the numeric expression to be evaluated.

<details><summary>Examples:</summary>

```
PRINT ABS(-1)
```
> Prints `1` the absolute value of -1.

```
X=ABS(-65)
PRINT X
```
> Prints `65` the absolute value of -65.

```
Y=ABS(-18+X)
PRINT Y
```
> Prints `83` the absolute value of the sum of the variable X from the previous example and the numeric literal -18.

</details>

***
# ATN

**TYPE:** [_Extended BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** ATN(_number_)

**Action:** Returns the [arc tangent](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions) of the numeric _float_ argument.
  - _float_ is floating number to be evaluated.

<details><summary>Examples:</summary>

```
PRINT ATN(1)
```
> Prints ~π/4 ( replace with actual value returned from AQ+ )~

</details>

***
# COS

**TYPE:** [_BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** COS(_number_)

**Action:** 

This mathematical function calculates the [cosine](https://en.wikipedia.org/wiki/Sine_and_cosine) of the number,
where the number is an angle in radians.

<details><summary>Examples:</summary>

```
10 PRINT COS(0)
20 X = COS( Y * 3.14159 / 180 ) : REM CONVERT DEGREES TO RADIANS
```

</details>

***
# EXP

**TYPE:** [_BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** EXP(_number_)

**Action:** 

This mathematical function calculates the [constant e
(2.71828)](https://en.wikipedia.org/wiki/E_(mathematical_constant))
raised to the power of the number given. A values greater
than approximately 87.33655 cause an [Overflow Error](plusBASIC-Error-Messages) to occur.

<details><summary>Examples:</summary>

```
10 PRINT EXP ( 1 )
20 X = Y * EXP ( Z * Q )
```

</details>

***
# INT

**TYPE:** [_BASIC_ Integer Function](BASIC-Statement-and-Function-Types)

**FORMAT:** INT(_numeric_)

**Action:** Returns the integer value of the expression. If the expression is positive, the fractional part is left off. If the expression is negative, any fraction causes the next lower integer to be returned.


<details><summary>Examples:</summary>

```
A = INT(A+.5)`
```
> Rounds A to nearest whole number

```
120 PRINT INT(99.4343), INT(-12.34)
```
>Prints  `99` and `-13`

</details>

***
# LOG

**TYPE:** [_BASIC_ Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** LOG(_numeric_)

**Action:** 

Returns the [natural logarithm](https://en.wikipedia.org/wiki/Natural_logarithm) (log to the base of e) of the
argument. If the value of the argument is zero or negative the BASIC
error message [?ILLEGAL QUANTITY](plusBASIC-Error-Messages) will occur.


<details><summary>Examples:</summary>

```
25 PRINT LOG(45/7)
```
> Prints    1.86075

```
10 NUM=LOG(ARG)/LOG(10)
```
?Calculates the LOG of ARG to the base 10 :

</details>

# RND

**TYPE:** [BASIC Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** RND(_numeric_)

**Action:** 

RND creates and returns a random floating-point value from 0.0 to 1.0. The computer generates a sequence of random numbers by performing calculations on a starting number, which in computer jargon is called a seed. The RND function is seeded on system power-up. The _numeric_
argument is a dummy, except for its sign (positive, zero, or negative).

If the _numeric_ argument is positive, the same "pseudorandom" sequence of numbers is returned, starting from a given seed value. Different number sequences will result from different seeds, but any sequence is repeatable by starting from the same seed number. Having a known sequence of "random" numbers is useful in testing programs.

If you choose a _numeric_ argument of zero, then RND returns the previously generated pseudorandom number. Negative arguments cause the RND 
function to be re-seeded with each function call.

_EXAMPLES of RND Function:_

Return random integers 0-49:

`220 PRINT INT(RND(1)*50)`

Simulates 2 dice:

`100 X=INT(RND(1)*6)+INT(RND(1)*6)+2`

Random integers from 1-1000:

`100 X=INT(RND(1)*1000)+1`

Random numbers from 100-249:

`100 X=INT(RND(1)*150)+100`

Random numbers between upper (U) and lower (L) limits:

`100 X=RND(1)*(U-L)+L`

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