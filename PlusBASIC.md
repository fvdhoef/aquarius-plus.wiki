# *Note: This page documents features that may not yet be available in your **Aquarius<sup>+</sup>** hardware or emulator. Please be patient as we try to get ahead of the documentation curve.* #

# Intro to PlusBASIC Programming
The **Aquarius<sup>+</sup>** uses a modern implementation of the original Aquarius BASIC called **PlusBASIC** with features from a variety of sources, including Extended BASIC, USB BASIC, MX BASIC, and GW-BASIC. The goal is to allow programs written for the original Aquarius to run, as-is, so that the legacy software will continue to function. Software that has been released for the Micro Expander / Aquarius MX should also run, as most of the commands are structured in the same way.

## Immediate vs. Program Modes ##
When interacting with a command-line based system like the **Aquarius<sup>+</sup>**, there are tasks that need to be done quickly, without writing a program to execute them. This is known as **Immediate Mode**, where commands are entered in a single line with no line numbers preceeding them. To begin we'll perform two tasks. The first is the `FRE(0)` command, which returns the amount of **FREe** RAM available for a BASIC program. It is just a number, so to show it on the screen, we have to tell the system to show it by using the `PRINT` command in front of it. Next is the command to list the contents of the current **DIRrectory** on the SD card, `DIR`. It already prints out the contents to the screen, so we don't have to add the `PRINT` command in front of it (in fact, the **Aquarius<sup>+</sup>** will complain if we do!). So, here are our two **immediate mode** commands:

**Immediate Mode Example**
```
PRINT FRE(0)
-32280
Ok
DIR
23-08-09 14:44 <DIR> demos
23-08-09 14:44 <DIR> games
23-08-09 14:44 <DIR> music
23-08-09 14:44 <DIR> roms
Ok
``` 
We could even string the two **immediate mode** commands together by using the `:` joining command...

**Immediate Mode Compound Statement Example**
```
PRINT FRE(0):DIR
-32274
23-08-09 14:44 <DIR> demos
23-08-09 14:44 <DIR> games
23-08-09 14:44 <DIR> music
23-08-09 14:44 <DIR> roms
Ok
``` 
This allows a small amount of sequential processing to be done in a single **immediate mode** command. Using **immediate mode** commands will become second nature to you, the more you interact with the **Aquarius<sup>+</sup>**. We'll cover more of **immediate mode** commands later, but for now you have a simple, direct way of interacting with the system.

Sometimes more logic or user interaction is needed, so a series of commands need to be chained together to complete the task along with looping, branching, or user input. This is known as **Program Mode**. In **program mode** commands are entered as a series of lines, each preceeded by a sequence of line numbers:

**Program Mode Example**
```
10 print fre(0)
20 dir
run
-32291
23-08-09 14:44 <DIR> demos
23-08-09 14:44 <DIR> games
23-08-09 14:44 <DIR> music
23-08-09 14:44 <DIR> roms
Ok
```
The above program does the same thing as the compound **immediate mode** commands, but it does so in one program that is easy to execute. Note that we use the **immediate mode** command `RUN` to make the program work. If we wanted to see the list of program commands, we would use the **immediate mode** command `LIST`. If we wanted to change any of the lines, we could retype or edit them, but that is a topic for later.

We could save this program for later use by entering the **immediate mode** command `SAVE "FRE-DIR.BAS"`, which would save this program to the current directory as a BASIC program file named "FRE-DIR.BAS". We could then use the **immediate mode** command `LOAD "FRE-DIR.BAS"` to put the program into memory, and then use the **immediate mode** command `RUN` to execute it, or we could combine the two commands into `RUN "FRE-DIR.BAS"` to load and run the program in one step.

## Comparing Legacy BASIC Graphics Commands to PlusBASIC ##
To fully unlock the capabilities of the **Aquarius<sup>+</sup>**, particularly those dealing with the advanced graphics and sound capabilities, commands from the earlier BASIC environments have to either be extended or new commands have to be added. For example, in Aquarius MX BASIC, the command to draw a line diagonally from the upper right corner to the lower left corner of the screen would look like this:

**MX BASIC**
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
* **Aquarius<sup>+</sup>** pixel resolution = 320 x 240, (0 to 319) x (0 to 239)

So, to do the same thing on the **Aquarius<sup>+</sup>** at the fine resolution, you have to expand the x and y values to the full range of pixels:

**PlusBASIC LineB Demo**
```
10 CLS
20 REM Set Bitmap Mode Here
30 LINEB (319,0)-(0,239)
```
plus-BASIC0-line-demo-2.png

Now we've fixed it! Interestingly, on the **Aquarius<sup>+</sup>**, the "bloxel" mode and bitmap modes can work at the same time, so we could write a program that does draws one diagonal in "bloxel" mode and the other diagonal in bitmap mode:

**PlusBASIC Line Combination Demo**
```
10 CLS
20 REM Set Bitmap Mode Here
30 LINEB (319,0)-(0,239)
40 LINE (0,0)-(79,71)
```
plus-BASIC0-line-demo-3.png

This draws a fine line from the upper right to lower left corners, and a coarse "bloxel" line from upper left to lower right. 

The "bloxels" used are actually combinations of sixty four **Aquarius<sup>+</sup>** character graphics that have been designed to represent a 2x3 grid of elements (2<sup>6</sup> = 64). Since they are characters, if you repeatedly hit the `RETURN` key in **immediate mode** the "bloxel" line will eventually scroll up the screen and disappear. The finer, bitmapped line will remain.

While the **bitmap mode** pixels are stored separately from those within the CHARACTER RAM, the underlying COLOR RAM settings are shared between the two. Let's expand our previous line combination demo by adding different colored lines. Both the `LINE` and `LINEB` commands have an optional color parameter after the x-y parameters which indicates the foreground (ink) color for the line. In our new cross-line demo, let's make the fine line `GREEN` (value 2) and the coarse line `RED`.

**PlusBASIC Color Line Combination Demo**
```
10 CLS
20 REM Set Bitmap Mode Here
30 LINEB (319,0)-(0,239),2
40 LINE (0,0)-(79,71),1
```
plus-BASIC0-line-demo-4.png

Notice that since the coarse line is drawn second, its `RED` color overwrites the `GREEN` of the finer line within the 8x8 area of overlap. If we again repeatedly press the `RETURN` key to get the coarse line to scroll up and off, notice that the COLOR RAM beneath remains in place. This is because color value does not scroll with the character value. The small patch of `RED` in the middle of the fine line remains.

***More to come...***