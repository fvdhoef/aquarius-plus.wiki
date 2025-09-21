# ARGS

**TYPE:** _plusBASIC_ system function

**FORMAT:** ARGS

**Action:** Returns the	number of arguments to the RUN statement.

<details><summary>Examples:</summary>

_Coming soon._

</details>

***
# ARGS

**TYPE:** _plusBASIC_ system statement_t_

**FORMAT:** ARGS arg { , arg ... }

**Action:** Specifies arguments to pass into a GOSUB subroutine.  This must appear on the same line as, and immediately follow the GOSUB call.

<details><summary>Examples:</summary>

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

</details>

***
# ARGS$

**TYPE:** _plusBASIC_ system function

**FORMAT:** ARGS$(argnum)

**Action:** Returns specified argument of the last RUN statement.

<details><summary>Examples:</summary>

_Coming soon._

</details>

***
# GETARGS

**TYPE:** _plusBASIC_ system statement_t_

**FORMAT:** GETARGS var { , var ... }

**Action:** Parses arguments passed into subroutine

<details><summary>Examples:</summary>

_Coming soon._

</details>

