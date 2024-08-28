# INT

**TYPE:** [_BASIC_ Integer Function](BASIC-Statement-and-Function-Types)

**FORMAT:** INT(_numeric_)

**Action:** 

Returns the integer value of the expression. If the expression
is positive, the fractional part is left off. If the expression is
negative, any fraction causes the next lower integer to be returned.


_EXAMPLES of INT Function:_


`A = INT(A+.5)`

Round A to nearest whole number

`120 PRINT INT(99.4343), INT(-12.34)`

Prints  `99` and `-13`

---
