# *Note: This page documents features that may not yet be available in your **Aquarius<sup>+</sup>** hardware or emulator. Please be patient as we try to get ahead of the documentation curve.* #

# Introduction #
This page will introduce you to the **Aquarius<sup>+</sup>** graphics capabilities through the **plusBASIC** programming environment. Since the **plusBASIC** is an amalgamation of legacy Aquarius BASIC enviroments, we'll have to discuss the differences between the various graphics modes on the **Aquarius<sup>+</sup>**.

## Comparing Legacy BASIC Graphics Commands to plusBASIC ##
To fully unlock the capabilities of the **Aquarius<sup>+</sup>**, particularly those dealing with the advanced graphics and sound capabilities, commands from the earlier BASIC environments have to either be extended or new commands have to be added. For example, in the original stock Aquarius, there was no `LINE` command. Lines had to be drawn using a succession of `PSET` (pixel set) commands to draw individual pixels.

However, in Aquarius Extended BASIC and MX BASIC, a `LINE (x1,y1)-(y1,y2)` command exists. To draw a line diagonally from the upper right corner to the lower left corner of the screen, type in and run the following short program:

**Extended / MX BASIC**
```
10 CLS
20 LINE (79,0)-(0,71)
```
![MX BASIC line demonstration](https://github.com/fvdhoef/aquarius-plus/blob/37f96d46cccc8b7bfcc09c63b38468982497b921/EndUser/images/mx-BASIC-line-demo.png)

On the **Aquarius<sup>+</sup>**, it should behave exactly the same way: a "bloxel" line (chunky pixels) is drawn from the upper right to the lower left corner of the screen. But the **Aquarius<sup>+</sup>** also has a high resolution bitmap mode, so we can draw a much finer line. To differentiate a bitmapped graphics routine from a "bloxel" routine, we use the extended command `LINEB (x1,y1)-(x2,y2)`... think of it as LINE BITMAP...

**plusBASIC**
```
10 CLS
20 OUT 224, 5
30 LINEB (79,0)-(0,71)
```
plus-BASIC-line-demo-1.png

But wait, it only drew a small line in the upper left corner, not across the full screen! That's because the resolution of the LINEB command is about four times greater than the original LINE command:
* Aquarius "bloxel" resolution = 80 x 72, (0 to 79) x (0 to 71)
* **Aquarius<sup>+</sup>** bitmap resolution = 320 x 240, (0 to 319) x (0 to 239)

So, to do the same thing on the **Aquarius<sup>+</sup>** at the fine resolution, you have to expand the x and y values to the full range of pixels:

**plusBASIC LineB Demo**
```
10 CLS
20 OUT 224, 5
30 LINEB (319,0)-(0,239)
```
plus-BASIC-line-demo-2.png

Now we've fixed it!

Interestingly, on the **Aquarius<sup>+</sup>**, the "bloxel" mode and bitmap modes can work at the same time, so we could write a program that draws one line in "bloxel" mode and the other line in bitmap mode:

**plusBASIC Line Combination Demo**
```
10 CLS
20 OUT 224, 5
30 LINEB (319,0)-(0,239)
40 LINE (79,0)-(0,71)
```
plus-BASIC-line-demo-3.png

This draws a coarse "bloxel" line from upper right to lower left and then a fine line on top of it. The problem is that for the most part, the "bloxel" line obscures the finer bitmap line. The "bloxels" used are actually combinations of sixty four **Aquarius<sup>+</sup>** character graphics that have been designed to represent a 2x3 grid of elements (2<sup>2x3</sup> = 64). Since they are characters, if you repeatedly hit the `RETURN` key in **immediate mode** the "bloxel" line will eventually scroll up the screen and disappear. The finer, bitmapped line will remain. But let's address the color issue...

Just as the **bitmap mode** pixels are stored separately from those within the CHARACTER RAM, the COLOR RAM settings for characters are also separated from bitmaps. Both the `LINE` and `LINEB` commands have an optional color parameter (after the x-y parameters) which indicates the foreground (ink) color for the line. In our new cross-line demo, let's draw a fine line in `GREEN` (value 2) over a coarse line in `RED`.

**plusBASIC Color Line Combination Demo**
```
10 CLS
20 OUT 224, 5
30 LINEB (319,0)-(0,239),2
40 LINE (79,0)-(0,71),1
```
plus-BASIC-line-demo-4.png

## The Graphics Mode Register ##
Let's go back and look at that `0UT 224, 5` command we've been using. This tells the **Aquarius<sup>+</sup>** to go into Bitmap + Text mode (with text BEHIND the bitmap). The command `OUT 224, 5` sets the **VCTRL** (Video Control) register at port **224** to a value of **5**. Each of the bits in this register control the mode in which the **Aquarius<sup>+</sup>** operates:
* **Bit 0** - Text Mode ON (1) or OFF (0)
* **Bits 1 & 2** - Graphics Mode
  * **00** - All graphics modes disabled
  * **01** - 64 x 32 Color Tilemap mode ON
  * **10** - 320 x 200 Bitmap mode ON
  * **11** - Currently unused
* **Bit 3** - Sprites enabled ON (1) or OFF (0)
* **Bit 4** - Text is in FRONT (1) of graphics layer or BEHIND (0)

If it's been a while since you've worked with binary math, let's look at the **VCTRL** register another way...
<table>
    <tr>
        <th>Bit&nbsp;7</th>
        <th>Bit&nbsp;6</th>
        <th>Bit&nbsp;5</th>
        <th>Bit&nbsp;4</th>
        <th>Bit&nbsp;3</th>
        <th>Bit&nbsp;2</th>
        <th>Bit&nbsp;1</th>
        <th>Bit&nbsp;0</th>
    </tr>
    <tr>
        <td colspan="3" align="center">Unused</td>
        <td colspan="1" align="center">Text Priority</td>
        <td colspan="1" align="center">Sprites Enable</td>
        <td colspan="2" align="center">Graphics Mode</td>
        <td colspan="1" align="center">Text Mode</td>
    </tr>
    <tr>
        <td colspan="1" align="center">0</td>
        <td colspan="1" align="center">0</td>
        <td colspan="1" align="center">0</td>
        <td colspan="1" align="center">0</td>
        <td colspan="1" align="center">0</td>
        <td colspan="1" align="center"><b>1</b></td>
        <td colspan="1" align="center">0</td>
        <td colspan="1" align="center"><b>1</b></td>
    </tr>
    <tr>
        <td colspan="1" align="center">128</td>
        <td colspan="1" align="center">64</td>
        <td colspan="1" align="center">32</td>
        <td colspan="1" align="center">16</td>
        <td colspan="1" align="center">8</td>
        <td colspan="1" align="center"><b>4</b></td>
        <td colspan="1" align="center">2</td>
        <td colspan="1" align="center"><b>1</b></td>
    </tr>
    <tr>
       <td colspan="8" align="center"><b>4 + 1 = 5</b> ⏩ Bitmap mode ON & Text mode ON & Text priority OFF (behind)</td>
    </tr>
</table>

And yes, you can also **read** the current value in the **VCTRL** register by using the `IN (224)` command, but since it returns a numeric value you'll have to process it to make use of it. For details on other **Aquarius<sup>+</sup>** registers, visit the IO Map section of the [Technical Resource Manual](https://github.com/fvdhoef/aquarius-plus/wiki/TRM%3A-Overview#io-map). 

**More to come...***