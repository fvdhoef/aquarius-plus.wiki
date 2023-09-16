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

` SET SPRITE S$ TILE T$ ATTR$ A$ POS X,Y ON`
> Sets tile and attributes for the individual spritles, positions the sprite at coordinates _X_,_Y_ and enables the sprite.

` SET SPRITE S1$ POS X1,Y1; S2$ X2,Y2; S3$ X3,Y3 `
> Moves sprites _S1$_, _S2$_, and _S3$_ to coordinates (_X1_,_Y1_), (_X2_,_Y2_), and (_X3_,_Y3_), respectively.


