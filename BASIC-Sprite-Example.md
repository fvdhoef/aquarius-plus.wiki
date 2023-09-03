# Creating and Manipulating Sprites in plusBASIC

## The Sprite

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
  ..F48888448884F..
  .F4888884488884F.
  F44444444444444F
  F44444444444444F
  F44FFFF44FFFF44F
  FFF.11.FF.11.FFF
  ...1111..1111...
```

is made up of three 8x8 tiles.

```
  ...FF...  ...F4884  4884F...
  ..F44F..  ..F48888  448884F..
  ..F44F..  .F488888  4488884F.
  ..F44F..  F4444444  4444444F
  .F4444F.  F4444444  4444444F
  .F4444F.  F44FFFF4  4FFFF44F
  F.4444.F  FFF.11.F  F.11.FFF
  F444444F  ...1111.  .1111...

and the third tile is the second one horizontally flipped.
