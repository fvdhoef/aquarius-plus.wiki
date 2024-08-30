# ARGS

**TYPE:** [_plusBASIC_ system pseudo-variable](BASIC-Statement-and-Function-Types)

**FORMAT:** ARGS

**Action:** Returns the	number of arguments to the RUN statement.

***Examples:***

---

# ARGS

**TYPE:** [_plusBASIC_ system statement](BASIC-Statement-and-Function-Types)

**FORMAT:** ARGS arg { , arg ... }

**Action:** Specifies arguments to pass into a GOSUB subroutine.  This must appear on the same line as, and immediately follow the GOSUB call.

***Examples:***

```
10 GOSUB 1000:ARGS 10,20,30,40
20 END
1000 GET ARGS A,B,C,D
1010 PRINT A;B;C;D
1020 RETURN

run
 10 20 30 40
Ok
```

---

# ARGS$

**TYPE:** [_plusBASIC_ system function](BASIC-Statement-and-Function-Types)

**FORMAT:** ARGS$(argnum)

**Action:** Returns specified argument of the last RUN statement.

***Examples:***

---

# GETARGS

**TYPE:** [_plusBASIC_ system statement](BASIC-Statement-and-Function-Types)

**FORMAT:** GETARGS var { , var ... }

**Action:** Parses arguments passed into subroutine

***Examples:***

