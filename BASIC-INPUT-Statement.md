# INPUT

**TYPE:** _BASIC_ I/O Statement

**FORMAT:** INPUT _variable_

**Action:** Displays prompt and accepts input from keyboard. 
  - _variable_ is a simple variable or array element.
  - Prints a question mark and space, after which the cursor is displayed.
    - The initial value of the variable is not displayed.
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
  - **ToDo** finish this

_Examples:_

**FORMAT:** INPUT "_prompt_" ; _variables_

**Action:** As above but displays the specified text before prompting for input.
  - _variables_ is either a single variable or a comma separated list of variables
  - _prompt_ is the text to be displayed before the question mark.
    - The text must be surrounded by quotation marks.
    - String expressions are not allowed.
  - **ToDo** finish this

_Examples:_

**FORMAT:** INPUT ( _row_ , _column_ ) , _minlen_ , _maxlen_ , _token_ _variable_

**Action:** Accepts data input at the specified screen position.
  - _row_ and _column_ specify the position at which data entry begins.
    - The initial value of the variable, is displayed at the specified location, immediately followed by the cursor.
  - _minlen_ specifies a minimum length for the entered data.
    - If the entered data is less than _minlen_ characters long, a beep is generated and data entry continues.
    - Trailing spaces are removed from the entry before checking the length.
  - _maxlen_ specifies the maximum length of the entered data.
    - When the entry length is equal to _maxlen_, any subsequent keystrokes will generate a beep and will not added to the entry.
    - A maximum of _maxlen_ + 1 characters will be displayed on screen during entry.
  - _token_ specifies the type of entry:
    - `INT` specifies an integer value.
      - _**This option is currently under development**_
<!--
      - _variable_ must be a numeric simple variable or array element.
      - The initial value of _variable_ is rounded to an integer using the same rules as the `INT` function/
      - The rounded value is converted to a string and displayed as the initial entry.
        - If the length of the resulting string is greater than _maxlen_, _Overflow error_ results.
      - The the rounded value is 0, the initial entry will be blank.
-->
    - `STR` specifies a string value.
      - _variable_ must be a string simple variable or array element.
        - If the initial length of string is greater than _maxlen_, _String too long error_ results.
      - **ToDo:** finish this
    - Action keys: **think of a better phrase**
      - **ToDo:** finish thi
