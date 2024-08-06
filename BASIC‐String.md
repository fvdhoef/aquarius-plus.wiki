# ARGS$

**TYPE:** [_plusBASIC_ string function](BASIC-Statement-and-Function-Types)

**FORMAT:** ARGS$ ( _index_ )

**Action:** Returns the	RUN argument string at index _index_

***Examples:***

---

# ASC$

**TYPE:** [_plusBASIC_ string function](BASIC-Statement-and-Function-Types)

***

**FORMAT:** ASC$ ( _hexstring_ )

**Action:** Convert hex_string to an ASCII string.
  - _hexstring_ is a string containing an even number of hexadecimal digits.
    - Returns a string of length 0 if the length of _hexstring_ is 0.
    - [Illegal Quantity](plusBASIC-Error-Messages) results if _hexstring_ contains an odd number of characters or any character is not a hexadecimal digit.

***Examples:***


``` 
10 READ H$ 
20 A$=ASC$(H$)
30 DATA FF
```

> Sets A$ to a ASCII character 255.

```
PRINT ASC$("30313233")
```

> Prints `0123` -- the ascii characters for hex values 30, 31, 32, and 33.

---