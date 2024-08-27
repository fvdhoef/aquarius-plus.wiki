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
