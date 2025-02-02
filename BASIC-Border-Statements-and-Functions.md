# SET BORDER

**TYPE:** [_plusBASIC v0.16d_ screen statement](BASIC-Statement-and-Function-Types)

**FORMAT:** SET BORDER  { CHR _character_ } { COLOR _fgcolor_ , _bgcolor_ }

**Action:** Sets the text screen border character and/or colors.
  - _character_ specifies the character to fill the border with.
    - This can be a numeric ASCII code or a string of which the first character will be used.
      - _Illegal quantity error_ results if the string has a length of zero.
  - _fgcolor_ and _bgcolor_ specifiy the foreground and background colors, respectively, of the border.
  - Either one of or both the CHR and COLOR clauses may be included.
    - _Syntax error~ occurs if neither clause is present.

<details><summary>Examples:</summary>

~~~
  SET BORDER CHR 42
~~~

Sets the border character to an asterisk.

~~~
  SET BORDER COLOR 7,0
~~~

Sets the border colors to white on black.

~~~
  SET BORDER CHR "@" COLOR 0,7
~~~

Sets the border character to the at sign and colors to black on white.

</details>

***
# CLEAR BORDER

**TYPE:** [_plusBASIC v0.16d_ screen statement](BASIC-Statement-and-Function-Types)

**FORMAT:** RESET BORDER

**Action:** Resets the text screen border character and colors.
  - The border character is set to space.
  - The border colors are set to the current default colors.
    - See **[SET COLOR](BASIC-Screen-Statements-and-Functions#set-color)** for details.
  - If the border offset has not been remapped, **CLS** will also reset the border.
  - **PRINT CHR$(11)** always resets the border.
