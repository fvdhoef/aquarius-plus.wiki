# POS

**TYPE:** [BASIC Screen Integer Function](BASIC-Statement-and-Function-Types)

**FORMAT:** POS(_dummy_)

**Action:** 

Tells you the current cursor position which, of course, is in the range of 0 through position 39 on an 80-character screen line. The dummy argument is ignored.

_EXAMPLES of POS Function:_

`1000 IF POS(0)>38 THEN PRINT CHR$(13)`

---
