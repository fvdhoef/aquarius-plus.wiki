# SETSPRITE

**TYPE:** _plusBASIC_ graphics statement

***

**FORMAT:** SETSPRITE _commandlist_ [ ; _commandlist_ ...]

**Action:** Sets the properties of a sprite.
  - _commandlist_ is a series of the following commands that set various properties of the sprite.
    - **ATTR** _attrlist_ 
      - _attrlist_ is a string of attributes to created with the **DEF ATTRLIST** statement.
    - **COLOR** _palletelist_
      - _palletelist_ is a string of palette numbers created with the **DEF COLORLIST** statement.
    - **TILE** _tilelist_ 
      - _tilelist_ is a string of tiles indexes created with the **DEF TILELIST** statement.
    - **ON**
      - Enables the sprite, making it visible on the screen.
    - **OFF**
      - Disables the sprite, making it no longer visible.
    - **POS** _x_ , _y_
      - Moves the sprite to screen pixel coordinate _x_ , _y_.

***Examples:***

` code `
> Explanation

