# SPC

**TYPE:** [_BASIC_ String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** SPC(_numeric_)

**Action:** 

The SPC function is used to control the formatting of data, as either an output to the screen or into a logical file. The number of spaces given by the _numeric_ argument are printed, starting at the first available position.

_EXAMPLE of SPC Function:_

```
10 PRINT"RIGHT "; "HERE &";
20 PRINT SPC(5)"OVER" SPC(14)"THERE"
RUN

RIGHT HERE &     OVER              THERE
```
---
