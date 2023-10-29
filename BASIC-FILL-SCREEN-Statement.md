# FILL SCREEN

**TYPE:** _plusBASIC_ graphics statement

***
**FORMAT:** FILL SCREEN ( _startcol_ , _startrow_ ) - ( _endcol_ , _endrow_ ) , _character_ , _forecolor_ , _backcolor_

**Action:** Fills a rectangular section of the text screen with the specified character and colors.
  - _startcol_ and _startrow_ specifies the upper-left corner of the rectangle.
  - _endcol_ and _endrow_ specifies the lower-right corner of the rectangle.
  - _character_ is either a numeric or string expression.
    - If numeric, it is the ASCII value of the character.
    - If string, the first character character is used.
  - _forecolor_ and _backcolor_ are the foreground and background color of the filled area.
  - Illegal Quantity results from any of the following conditions:
    - _startcol_ or _endcol_ are not in the range 0 through 39.
    - _startrow_ or _endrow_ are not in the range 0 through 24.
    - _endcol_ is less than _startcol_ or _endrow_ is less than _startrow_.
    - _character_ is string with length zero, a number not in the range 0 through 255.
    - _forecolor_ or _backcolor_ are not in the range 0 through 15.

***
**FORMAT:** FILL SCREEN COLOR _forecolor_ , _backcolor_

**Action:** Fills the entire screen with foreground color _forecolor_ and background color _backcolor_.
  - Illegal Quantity results if _forecolor_ or _backcolor_ are not in the range 0 through 15.
