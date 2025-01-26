# LEFT$

**TYPE:** _BASIC_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** LEFT$(_string_,_integer_)

**Action:** Returns a string comprised of the leftmost _integer_ characters of the _string_. The integer argument value must be in the range 0 to 255. If the integer is greater than the length of the string, the entire string will be returned. If an _integer_ value of zero is used,
then a null string (of zero length) is returned.

<details><summary>Examples:</summary>

```
  10 A$ = "AQUARIUS COMPUTERS"
  20 B$ = LEFT$(A$,8): PRINT B$
  RUN

  AQUARIUS
```

</details>

*** 

# MID$

**TYPE:** _BASIC_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** MID$(_string_,_numeric-1_[,_numeric-2_])

**Action:** 

The MID$ function returns a sub-string which is taken from within a larger _string_ argument. The starting position of the sub-string is defined by the _numeric-1_ argument and the length of the sub-string by the _numeric-2_ argument. Both of the numeric arguments can have values ranging from 0 to 255.

If the _numeric-1_ value is greater than the length of the _string_, or if the _numeric-2_ value is zero, then MID$ gives a null string value.  If the _numeric-2_ argument is left out, then the _BASIC_ will assume that a length of the rest of the string is to be used.  If the source string has fewer characters than _numeric-2_, from the starting position to the end of the string argument, then the whole rest of the string is used.

_EXAMPLE of MID$ Function:_

```
10 A$="GOOD"
20 B$="MORNING EVENING AFTERNOON"
30 PRINT A$ + MID$(B$,8,8)

GOOD EVENING
```

***

# RIGHT$

**TYPE:** _BASIC_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** RIGHT$(_string_,_numeric_)

**Action:** 
The RIGHT$ function returns a sub-string taken from the right-most end of the _string_ argument.  The length of the sub-string is defined by the _numeric_ argument which can be any integer in the range of 0 to 255.  If the value of the numeric expression is zero, then a null string ("") is returned.  If the value you give in the _numeric_ argument is greater than the length of the _string_ then the entire string is returned.

_EXAMPLES of RIGHT$ Function:_

```
10 MSG$="Aquarius+ Computer"
20 PRINT RIGHT$(MSG$,8)
RUN

Computer
```

***
# TRIM$

**TYPE:** plusBASIC _v0.21x_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** TRIM$ ( _string_ )

**Action:** Trims white space characters from both ends of string.
 - _string_ is the string to be trimmed.
 - Whitespace characters are characters with an ASCII value less than or equal to 32 (Space).

<details><summary>Examples:</summary>

```
TRIM$("   123   ")
```
> Returns string `123`


```
TRIM$("      ")
```
> Returns string with length 0.

</details>

**FORMAT:** TRIM$(_string_,_chars_)

**Action:** As above, but trims the specified characters from each end of the string.
 - _chars_ is a string containing a list of characters to be trimmed.

<details><summary>Examples:</summary>

```
TRIM$("@@@123@@@","@") 
```
> Returns string `123`.

```
TRIM$("@@@@@@","@") 
```
> Returns string with length 0.

```
TRIM$("#*#abc#*#","*#")
```
> Returns string `abc`.

</details>

***
# TRIML$

**TYPE:** plusBASIC _v0.21x_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** TRIML$ ( _string_ )

**Action:**  As above but trims whitespace characters from the left end of the string.

<details><summary>Examples:</summary>

```
PRINT TRIML$("   123   ");"x" `
```
> Returns string `123   `.

```
TRIML$("      ")
```
> Returns string with length 0.

</details>

**FORMAT:** TRIML$(_string_,_chars_)

**Action:** As above, but trims the specified characters from the left end of the string.

<details><summary>Examples:</summary>

```
TRIML$("@@@123@@@","@") 
```
> Returns string `123@@@`.

```
TRIML$("@@@@@@","@")
```
> Returns string with length 0.

```
TRIML$("#*#abc#*#","*#")
```
> Returns string `abc#*#`.

</details>

***
# TRIMR$

**TYPE:** plusBASIC _v0.21x_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** TRIMR$ ( _string_ )

**Action:**  As above but trims whitespace characters from the left end of the string.

<details><summary>Examples:</summary>

```
TRIMR$("   123   ")
```
> Returns string `   123`.

```
TRIMR$("      ")
```
> Returns string with length 0.

</details>

**FORMAT:** TRIMR$(_string_,_chars_)

**Action:** As above, but trims the specified characters from the left end of the string.

<details><summary>Examples:</summary>

```
 TRIMR$("@@@123@@@","@")
```
> Returns string `@@@123`.

```
TRIMR$("@@@@@@","@")
```
> Returns string with length 0.

`''
TRIMR$("#*#abc#*#","*#")
'''
> Returns string `#*#abc`.

</details>

***
# FILEDIR$

**TYPE:** plusBASIC _v0.21i_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** FILEDIR$ ( _filespec_ )

**Action:** Returns the directory portion of a file specification.
 - _filespec_ is a string containing the file specification.
 - Returns an empty string if the filespec does not contain directory name(s),

<details><summary>Examples:</summary>

```
FILEDIR$("file.ext")
```
> Returns string with length 0.

```
FILEDIR$("/no_ext")
```
> Returns string `/`

```
FILEDIR$("/a/b/file.tmp")
```
> Returns string `/a/b/`

```
FILEDIR$("a/")
```
> Returns string `a/`

</details> 

***
# FILEEXT$

**TYPE:** plusBASIC _v0.21i_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** FILEDIR$ ( _filespec_ )

**Action:** Returns the extension portion of a filename.
 - _filespec_ is a string containing the filename.
 - Returns an empty string if the filename does not contain and extension.

<details><summary>Examples:</summary>

```
FILEEXT$("file.ext")
```
> Returns string `ext`

```
FILEEXT$("no_ext")
```
> Returns string with length 0.

```
FILEEXT$("/a/b/file.tmp")
```
> Returns string `tmp`

```
FILEEXT$("a/")
```
> Returns string with length 0.

</details> 

***
# TRIMDIR$

**TYPE:** plusBASIC _v0.21i_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** TRIMDIR$ ( _filespec_ )

**Action:** Returns a file specification with the directory portion removed.
 - _filespec_ is a string containing the file specification.
 - Returns an empty string if _filespec_ contains only directory name(s).

<details><summary>Examples:</summary>

```
TIMRDIR$("file.ext")
```
> Returns string `file.ext`

```
TRIMDIR$("/no_ext")
```
> Returns string `no_ext`

```
TRIMDIR$("/a/b/file.tmp")
```
> Returns string `file.tmp`

```
TRIMDIR$("a/")
```
> Returns string with length 0.

</details> 

***
# TRIMEXT$

**TYPE:** plusBASIC _v0.21i_ [String Function](BASIC-Statement-and-Function-Types)

**FORMAT:** TRIMEXT$ ( _filespec_ )

**Action:** Returns a filename with the extension removed.
 - _filespec_ is a string containing the filename.
 - Returns an empty string if _filespec_ contains only an extension.

<details><summary>Examples:</summary>

```
TIMRDIR$("file.ext")
```
> Returns string `file`

```
TRIMDIR$("/no_ext")
```
> Returns string `/no_ext`

```
TRIMDIR$("/a/b/file.tmp")
```
> Returns string `/a/b/file`

```
TRIMDIR$(".txt")
```
> Returns string with length 0.

</details> 
