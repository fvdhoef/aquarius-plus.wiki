# INPUT

**TYPE:** _BASIC_ I/O Statement

**FORMAT:** INPUT _variable_

**Action:** Displays prompt and accepts input from keyboard. 
  - _variable_ is a simple variable or array element.
  - Prints a question mark and space, after which the cursor is displayed.
    - The user then types the data to be assigned to the variable, then the _Enter_ key.
    - The _Backspace_ key will delete the character to the left of the cursor.
      - If there are no characters to delete, a beep is generated.
    - If _Enter_ is pressed with no characters entered, `INPUT` ends leaving the variable unchanged.
    - If a numeric variable is specified and the entered data is not a valid numeric literal:
      - The message `? Redo from start` is displayed on a new line.
      - The question mark is printed at the beginning of the next line and entry starts over.

_Examples:_

**FORMAT:** INPUT _variable_list_

**Action:** As above with multiple entries. 
  - _variable_list_ is a series of variables separated by commas.

_Examples:_

**FORMAT:** INPUT "_prompt_" ; _variable_list_

**Action:** As above but displays the specified text before prompting for input.

_Examples:_

