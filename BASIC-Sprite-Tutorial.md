# BASIC Sprite Example

## _** This tutorial is out of date**_

## The sprite

This starfighter sprite using default text screen palette (1 = Red, 4 = Blue, 8 = Light Gray, F = Dark Gray)


```
      ...FF...
      ..F44F..
      ..F44F..
      ..F44F..
      .F4444F.
      .F4444F.
      F.4444.F
      F444444F
  ...F48844884F...
  ..F4888448884F..
  .F488884488884F.
  F44444444444444F
  F44444444444444F
  F44FFFF44FFFF44F
  FFF.11.FF.11.FFF
  ...1111..1111...
```

is made up of three 8x8 tiles.

```
  ...FF...  ...F4884  4884F...
  ..F44F..  ..F48884  48884F..
  ..F44F..  .F488884  488884F.
  ..F44F..  F4444444  4444444F
  .F4444F.  F4444444  4444444F
  .F4444F.  F44FFFF4  4FFFF44F
  F.4444.F  FFF.11.F  F.11.FFF
  F444444F  ...1111.  .1111...
```

and the third tile is the second one horizontally flipped.

## Defining the tiles
```
SET TILE 0 TO $"000FF00000F44F0000F44F0000F44F000F4444F00F4444F0F044440FF444444F" 
SET TILE 1 TO $"000F488400F488880F488888F4444444F4444444F44FFFF4FFF0110F00011110" 
```
## Defining and creating the Sprite
The sprite is made up of spritles 0 at offset 0,4, 1 at offset 0,8, and 2 at offset 8,8.
```
DEF SPRITE S$ = 0,4,0 ; 1,0,8 ; 2,8,8
```
The spritles will use tiles 0, 1, and 1, respectively.
```
DEF TILELIST T$ = 0,1,1
```
The spritles all use the default attributes, except the third one, which is flipped horizontally.
```
DEF ATTRLIST A$ = 0,0,2
```
The sprite is then created.
```
SET SPRITE S$ TILE T$ ATTR A$ 
```
Then sprites are enabled, and the sprite is displayed.
```
SCREEN 4 
SET SPRITES S$ POS 152,92 ON
```