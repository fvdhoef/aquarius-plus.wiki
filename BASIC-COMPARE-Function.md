# COMPARE

**TYPE:** _plusBASIC_ relational function

***

**FORMAT:** COMPARE ( * _array_, * _array_ )

**Action:** Compares two arrays.
  - _array_ is an array variable name with no parentheses after it.
    - `Undimensioned array error` if either array has not be defined with the `DIM` statement.
  - Returns:
    - `-1` (True) if both arrays contain identical data.
    - `0` (False) if the array contents differ or the array sizes are not the same.

***Examples:***

```
DIM A(1),B(1),C(2)
PRINT COMPARE(*A,*B)
PRINT COMPARE(*A,*C)
A(1)=9
PRINT COMPARE(*A,*B)
```
> Prints `-1`, `0`, and `0`

***

**FORMAT:** KEYWORD _arg_ , _arg_ ...

**Action:** descriptive text
  - 
    -
  - 
    -
  - 
    -

***Examples:***

` code `
> Explanation

