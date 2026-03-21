# INPUT

**TYPE:** _BASIC_ I/O Statement

**FORMAT:** INPUT _variable_

**Action**: Displays prompt and accepts input from keyboard. 
  - _variable_ is a simple variable or array element.
  - Prints a question mark and space, after which the cursor is displayed.
    - The user then types the data to be assigned to the variable, then the _Enter_ key.
    - The _Backspace_ key will delete the character to the left of the cursor.
      - If there are no characters to delete, a beep is generated.
    - If _Enter_ is pressed with no characters entered, `INPUT` ends leaving the variable unchanged.
    - If a numeric variable is specified and the entered data is not a valid numeric literal:
      - The message `? Redo from start` is displayed on a new line.
      - The question mark is printed at the beginning of the next line and entry starts over.


**FORMAT:** INPUT _variable_list_





**Action**: Displays prompt and accepts input from keyboard. 
  - _variable_list_ is a series of one or more variables separated with commas.
    - Each variable can be a simple variable or array element.
    - Both numeric and string variables are allowed
  - Prints a question mark and space, after which the cursor is displayed.
  - The user types the valu

The word INPUT may be followed by any text contained in quote marks
(""). This text is PRINTed on the screen, followed by the question mark.

After the text comes a semicolon (;) and the name of one or more
variables separated by commas. This variable is where the computer
stores the information that the operator types. The variable can be any
legal variable name, and you can have several different variable
names, each for a different input.

EXAMPLES of INPUT Statement:

```
100 INPUT A
110 INPUT B, C, D
120 INPUT "PROMPT"; E
```


Now the next question mark, for line 110, appears. If we type only
one number and hit the \<RETURN\>, the Aquarius will now display 2
question marks (??), which means that more input is required. You can
just type as many inputs as you need separated by commas, which prevents
the double question mark from appearing. If you type more data than the
INPUT statement requested, the [?Extra Ignored message](plusBASIC-Error-Messages) appears, which
means that the extra items you typed were not put into any variables.

Line 120 displays the word PROMPT before the question mark appears. The
semicolon is required between the prompt and any list of variables.

The INPUT statement can never be used outside a program. The Aquarius
needs space for a buffer for the INPUT variables, the same space that
is used for commands.

---

