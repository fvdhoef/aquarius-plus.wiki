# Expressions and Operators

An expression may be simply a string or numeric constant, or a variable, or it may combine constants and variables with operators to produce a single value.

Operators perform mathematical or logical operations on values. The the three categories of operators provided by plusBASIC are, in order of precedence:
  - Arithmetic
  - Relational
  - Logical

## Arithmetic Operators

The arithmetic operators, in order of precedence, are:
  |     |      |
  | :----: | ---- |
  | **^**  | Exponentition |
  | **-**  | Negation      |
  | **\*** **/** **MOD** | Multiplication, Division, and Modulus |
  | **+** **-** | Addition and Subtraction |

To change the order in which the operations are performed, use parentheses- Operations within parentheses are performed first. Inside parentheses, the usual order of operations is maintained.

Here are some sample algebraic expressions and their plusBASIC counterparts:

| Algebraic Expression | plusBASIC Expression |
| :------------------: | :------------------: |
|  $X+2Y$              | `X+2*Y`   | 
|  $X-\frac{Y}{Z}$     | `X-Y/Z`   |
|  $\frac{XY}{Z}$      | `X*Y/Z`   |
|  $\frac{X+Y}{Z}$     | `(X+Y)/Z` |
|  $(X^2)^Y$           | `(X^2)^Y` |
|  $X^{Y^Z}$           | `X^(Y^Z)` |
|  $X(-Y)$             | `X*-Y`    |

## Overflow And Division By Zero 

A `Division by zero error` occurs if:
 - during the evaluation of an expression, a division by zero is encountered
 - the evaluation of an exponentiation results in zero being raised to a negative power

An `Overflow error` results if the absolute value of an expression evaluates to a number greater than $`1.70141*10^{38}`$ or less than $`5.87747*10^{-39}`$

