# USR

**TYPE:** [BASIC Floating-Point Function](BASIC-Statement-and-Function-Types)

**FORMAT:** USR(_numeric_)

**Action:** 

The `USR` function jumps to a User callable machine language SubRoutine which has its starting address pointed to by the contents of memory locations 14340-14341. The starting address is established before calling the `USR` function by using `POKE` statements to set up locations 14340-14341. Unless `POKE` statements are used, locations 14340-14341 will give you an [?FC error message](plusBASIC-Error-Messages).

The value of the _numeric_ argument is stored in the floating-point accumulator starting at location 14564, for access by the Assembler code, and the result of the `USR` function is the value which ends up there when the subroutine returns to BASIC.

_EXAMPLES of USR Function:_

```
10 B=T*SIN(Y)
20 C=USR(B/2)
30 D=USR(B/3)
```

---