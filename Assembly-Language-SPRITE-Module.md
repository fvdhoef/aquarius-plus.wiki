# SPRITE Module

This module contains routines to create and manipulate sprites.

A sprite is made up of individual 8x8 pixel spritles.

***
## gfx_sprite_set_attrs

 |            |   |
 | --------   | - |
 | *Input*    | _C_: Attribute Count | 
 |            | _DE_: Attribute List Address | 
 |            | _HL_: Sprite Definiton Address | 
 | *Output*   | Flags: NZ if attribute count <> spritle count | 
 | *Clobbers* | _A,_BC_,_DE_ | 
 
**Action:** Sets the attributes of the individual spritles in a sprite.
 - _AttrList_ is a list of one byte sprite attributes.
 - _AttrCount_ is the number of attributes in the list.
 - _SpriteDef_ is a sprite definition structure.

***Example:***
``` 
ATTR_LIST: BYTE O,O,SPR_HFLIP
ATTR_COUNT EQU $ - SPACESHIP_ATTRS
LD C,ATTR_COUNT
LD DE,ATTR_LIST
LD HL,SPRITE_DEF
LD IX,GFX_SPRITE_ATTRS
CALL EXEC_GFX_ROUTINE
```
> Sets the horizontal flip attribute of the third spritle in sprite SPRITE_DEF.
 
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
 
