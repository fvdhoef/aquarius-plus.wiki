***This PAGE is in ACTIVE development. Thank you for your patience as we balance coding with documentation.***
## Foreword ##
The **Aquarius<sup>+</sup>** is an open-source 8-bit Z80-based computer system developed as a successor to the failed **Mattel Aquarius** computer. It has two hardware implementations, the [Standard Edition](Quick-Start) and the [Mini Edition](Quick-Start-Mini), and also has emulators for Windows, MacOS, and Linux, all kept in parity with each other as system updates are released. In reimagining the system, it became apparent that new commands would be required to take advantage of the extended features of the **Aquarius<sup>+</sup>**, so a revised BASIC language, **plusBASIC**, was created to achieve backwards compatibility with original software, and so that new commands, functions, and objects could be incorporated into the lexicon.

This wiki document, the **plusBASIC User Guide** is an attempt to collect and present all of this information to a wide range of users, from the newcomer to the more experienced developer. It is a companion to the [**plusBASIC Programmer's Reference Guide**](plusBASIC-Programmer's-Reference-Guide), a thorough and exhaustive collection of all commands, functions, and objects, updated in real time as features are enhanced. There are also Tutorials, Quick References, and other documents that have been around since the beginning of the project. The content in these pages will be more deliberately curated and incorporated into the **plusBASIC User Guide** and [**plusBASIC Programmer's Reference Guide**](plusBASIC-Programmer's-Reference-Guide) as the language, OS, and environment mature.

As enthusiasm for the **Aquarius<sup>+</sup>** grows, it is important to acknowledge the dedication and passion of the volunteers who work to improve the system. This is a **hobby** for every one of the individuals listed below, so be considerate and supportive in your interaction with them:
* **Frank van den Hoef** - System Architect and designer of the virtual & physical hardware, the emulators, and associated system releases, as well as lead of the "
* **Curtis F Kaylor** - Software Architect and programmer for the **Aquarius<sup>+</sup>** Kernel, SYSROM, and lead of **plusBASIC programmers** working group
* **Mack Wharton** - Software developer and contributor to core Kernel modules, and **Aquarius** historian
* **Matt Pilz** - Contributor and developer of **AquariusDraw** screen, CHRSET, and PALLETTE editing tool
* **Mike Hogsett** - Technical writer and contributing editor of **Aquarius<sup>+</sup> Programmer's Reference Guide**
* **Roy Templeman** - Developer and software publisher, contributor to **plusBASIC programmers** working group
* **Jay Mundy** - Developer and software publisher, contributor to **plusBASIC programmers** working group
* **Sean Harrington** - **Aquarius<sup>+</sup>** system evangelist, contributing editor of the **plusBASIC User Guide**, cheerleader, and sometimes developer

## Table of Contents ##
***In development***
* [Overview](plusBASIC-User-Guide%3A-An-Overview)
  * [Introduction](plusBASIC-User-Guide%3A-An-Overview#Introduction)
  * [A Brief History of the Aquarius Computer](plusBASIC-User-Guide$3A-An-Overview#a-brief-history-of-the-aquarius-computer)
  * [BASIC and plusBASIC](plusBASIC-User-Guide%3A-An-Overview#BASIC-and-plusBASIC)


## Immediate vs. Program Modes ##
***To be relocated***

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

