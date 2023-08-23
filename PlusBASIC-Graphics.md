# *Note: This page documents features that may not yet be available in your **Aquarius<sup>+</sup>** hardware or emulator. Please be patient as we try to get ahead of the documentation curve.* #

# Introduction #
This page will introduce you to the **Aquarius<sup>+</sup>** graphics capabilities through the PlusBASIC programming environment. Since the PlusBASIC is an amalgamation of legacy Aquarius BASIC enviroments, we'll have to discuss the differences between the various graphics modes on the **Aquarius<sup>+</sup>**.

## Comparing Legacy BASIC Graphics Commands to PlusBASIC ##
To fully unlock the capabilities of the **Aquarius<sup>+</sup>**, particularly those dealing with the advanced graphics and sound capabilities, commands from the earlier BASIC environments have to either be extended or new commands have to be added. For example, in the original stock Aquarius, there was no `LINE` command. Lines had to be drawn using a succession of `PSET` (pixel set) commands to draw individual pixels.

In Aquarius Extended BASIC and MX BASIC, the `LINE (x1,y1)-(y1,y2)` command can be used. To draw a line diagonally from the upper right corner to the lower left corner of the screen, the following command would be used:

**Extended / MX BASIC**
```
10 CLS
20 LINE (79,0)-(0,71)
```
![MX BASIC line demonstration](https://github.com/fvdhoef/aquarius-plus/blob/37f96d46cccc8b7bfcc09c63b38468982497b921/EndUser/images/mx-BASIC-line-demo.png)

On the **Aquarius<sup>+</sup>**, it should behave exactly the same way: a "bloxel" line (chunky pixels) drawn from the upper right to the lower left corner of the screen. But the **Aquarius<sup>+</sup>** has a high resolution bitmap mode, so we should be able to draw a much finer line. To differentiate a bitmapped graphics routine from a "bloxel" routine, we use the extended command `LINEB (x1,y1)-(x2,y2)`... think of it as LINE BITMAP...

**PlusBASIC**
```
10 CLS
20 REM Set Bitmap Mode here
30 LINEB (79,0)-(0,71)
```
plus-BASIC-line-demo-1.png

But wait, it only drew a small line in the upper left corner, not across the full screen! That's because the resolution of the LINEB command is about four times greater than the original LINE command:
* Aquarius "bloxel" resolution = 80 x 72, (0 to 79) x (0 to 71)
* **Aquarius<sup>+</sup>** bitmap resolution = 320 x 240, (0 to 319) x (0 to 239)

So, to do the same thing on the **Aquarius<sup>+</sup>** at the fine resolution, you have to expand the x and y values to the full range of pixels:

**PlusBASIC LineB Demo**
```
10 CLS
20 REM Set Bitmap Mode Here
30 LINEB (319,0)-(0,239)
```
plus-BASIC-line-demo-2.png

Now we've fixed it!

Interestingly, on the **Aquarius<sup>+</sup>**, the "bloxel" mode and bitmap modes can work at the same time, so we could write a program that draws one diagonal in "bloxel" mode and the other diagonal in bitmap mode:

**PlusBASIC Line Combination Demo**
```
10 CLS
20 REM Set Bitmap Mode Here
30 LINEB (319,0)-(0,239)
40 LINE (0,0)-(79,71)
```
plus-BASIC-line-demo-3.png

This draws a fine line from the upper right to lower left corners, and a coarse "bloxel" line from upper left to lower right. 

The "bloxels" used are actually combinations of sixty four **Aquarius<sup>+</sup>** character graphics that have been designed to represent a 2x3 grid of elements (2<sup>2x3</sup> = 64). Since they are characters, if you repeatedly hit the `RETURN` key in **immediate mode** the "bloxel" line will eventually scroll up the screen and disappear. The finer, bitmapped line will remain.

While the **bitmap mode** pixels are stored separately from those within the CHARACTER RAM, the underlying COLOR RAM settings are shared between the two. Let's expand our previous line combination demo by adding different colored lines. Both the `LINE` and `LINEB` commands have an optional color parameter after the x-y parameters which indicates the foreground (ink) color for the line. In our new cross-line demo, let's make the fine line `GREEN` (value 2) and the coarse line `RED`.

**PlusBASIC Color Line Combination Demo**
```
10 CLS
20 REM Set Bitmap Mode Here
30 LINEB (319,0)-(0,239),2
40 LINE (0,0)-(79,71),1
```
plus-BASIC-line-demo-4.png

Notice that since the coarse line is drawn second, its `RED` color overwrites the `GREEN` of the finer line within the 8x8 area of overlap. If we again repeatedly press the `RETURN` key to get the coarse line to scroll up and off, notice that the COLOR RAM beneath remains in place. This is because color value does not scroll with the character value. The small patch of `RED` in the middle of the fine line remains.