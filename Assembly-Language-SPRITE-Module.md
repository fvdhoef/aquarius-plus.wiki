# SPRITE Module

This module contains routines to create and manipulate sprites.

A sprite is made up of individual 8x8 pixel spritles.

***
## gfx_sprite_set_attrs

 |            |   |
 | --------   | - |
 | *Input*    | _C_: AttrCount | 
 |            | _DE_: AttrList Address | 
 |            | _HL_: SpriteDef Address | 
 | *Output*   | Flags: NZ if tile count <> spritle count | 
 | *Clobbers* | _A,_BC_,_DE_ | 
 
**Action:** Sets the attributes of the individual spritles in a sprite.
 - _AttrList_ is a list of one byte sprite attributes.
 - _AttrCount_ is the number of attributes in the list.
 - _SpriteDef_ is a sprite definition structure.

***Example:***
``` 
SPACESHIP_ATTRS: BYTE O,O,SPR_HFLIP
SPACESHIP_ATTRCOUNT EQU $ - SPACESHIP_ATTRS
LD C,SPACESHIP_ATTRCOUNT
LD DE,SPACESHIP_ATTRS
LD HL,SPACESHIP_SPRITE
LD IX,GFX_SPRITE_ATTRS
CALL EXEC_GFX_ROUTINE
```
> Sets the horizontal flip attribute of the third spritle in sprite SPACESHIP.
 
***
## routine_name

| Input    | | |
|          | | |
| Output   | | |
|          | | |
| Clobbers | | |
 
**Action:** descriptive text
 - 
 - 
 - 

***Examples:***

` code `
> Explanation
 
