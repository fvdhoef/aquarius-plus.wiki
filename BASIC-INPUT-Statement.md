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

**FORMAT:** INPUT "_prompt_" ; _variables_

**Action:** As above but displays the specified text before prompting for input.
  - _variables_ is either a single variable or a comma separated list of variables
  - _prompt_ is the text to be displayed before the question mark.
    - The text must be surrounded by quotation marks.
    - String expressions are not allowed.

_Examples:_

**FORMAT:** INPUT ( _row_ , _column_ ) , _maxlen_ , _minlen_ , _type_ _variable_

** Action:** Accepts data input at the specified screen position.
  - 
