# SPRITE Module

This module contains routines to create and manipulate sprites.

A sprite is made up of individual 8x8 pixel spritles.

***
## gfx_sprite_set_attrs

 |            |   |
 | --------   | - |
 | **Input**    | **C**: _Attribute Count_ | 
 |            | **DE**: _Attribute List_ Address | 
 |            | **HL**: _Sprite Definition_ Address | 
 | **Output**   | **Flags**: _NZ_ if attribute count <> spritle count | 
 | **Clobbers** | **A**,**BC**,**DE** | 
 
**Action:** Sets the attributes of the individual spritles in a sprite.
 - _Attribute List_ is a list of one byte sprite attributes.
 - _Attribute Count_ is the number of attributes in the list.
 - _Sprite Definition_ is a sprite definition structure.

***Example:***
``` 
ATTR_LIST: BYTE O,O,SPR_HFLIP
ATTR_COUNT EQU $ - ATTR_
LD C,ATTR_COUNT
LD DE,ATTR_LIST
LD HL,SPRITE_DEF
LD IX,GFX_SPRITE_ATTRS
CALL EXEC_GFX_ROUTINE
```
> Sets the horizontal flip attribute of the third spritle in sprite _SPRITE_DEF_.
 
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
 
